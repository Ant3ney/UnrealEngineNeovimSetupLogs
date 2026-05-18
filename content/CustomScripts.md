+++
date = '2025-08-31T13:50:56-07:00'
draft = false
title = 'CustomScripts'
+++

## Build .rsp file to include all Unreal Engine Source File
I'm talking about the engine source files and not the project source files.

```javascript
/**
 * Generate a clang++ response (.rsp) file that includes:
 *   -I <dir>   for every directory that contains at least one header
 *   ...plus all parent directories up to the scanned root.
 *
 * NOTES:
 * - No -include lines are emitted (per request).
 * - Duplicates are deduped.
 */

const fs = require('fs');
const fsp = require('fs/promises');
const path = require('path');

// ---------- CLI parsing ----------
const args = process.argv.slice(2);
if (args.length === 0) {
  console.error('Usage: node make-ue5-rsp.js <root1> [<root2> ...] --out <file> [--exts=.h,.hpp,.inl] [--posix|--win] [--dry]');
  process.exit(1);
}

function getFlag(name, fallback = undefined) {
  const i = args.findIndex(a => a === name || a.startsWith(name + '='));
  if (i === -1) return fallback;
  const val = args[i].includes('=') ? args[i].split('=').slice(1).join('=') : args[i + 1];
  if (!val || val.startsWith('--')) return fallback;
  return val;
}
function hasFlag(name) {
  return args.includes(name);
}

// Positional roots (everything until first `--...`)
const firstOpt = args.findIndex(a => a.startsWith('--'));
const roots = (firstOpt === -1 ? args : args.slice(0, firstOpt)).map(r => path.resolve(r));
if (roots.length === 0) {
  console.error('Error: You must provide at least one root path to scan.');
  process.exit(1);
}
const outFile = getFlag('--out', 'ue5_all_includes.rsp');
const extsCsv = getFlag('--exts', '.h,.hpp,.inl');
const forceWin = hasFlag('--win');
const forcePosix = hasFlag('--posix') || !forceWin; // default to posix (forward slashes)
const dryRun = hasFlag('--dry');

// ---------- Config ----------
const HEADER_EXTS = new Set(
  extsCsv.split(',').map(s => s.trim().toLowerCase()).filter(Boolean)
);

// Directories to skip anywhere in the path (by name match)
const SKIP_DIR_BASENAMES = new Set([
  '.git', '.hg', '.svn', '.vs', '.idea', 'node_modules', '__pycache__',
  'Binaries', 'DerivedDataCache', 'Intermediate', 'Saved', 'Content',
  'Documentation', 'Extras', 'FeaturePacks', 'Samples', 'Templates'
]);

// Fast substring patterns to skip large irrelevant subtrees by path fragment:
const SKIP_PATH_FRAGMENTS = [
  `${path.sep}Binaries${path.sep}`,
  `${path.sep}Intermediate${path.sep}`,
  `${path.sep}DerivedDataCache${path.sep}`,
  `${path.sep}Saved${path.sep}`,
  `${path.sep}Content${path.sep}`,
  `${path.sep}.git${path.sep}`,
  `${path.sep}.vs${path.sep}`,
  `${path.sep}.idea${path.sep}`,
  `${path.sep}node_modules${path.sep}`
];

// ---------- Helpers ----------
const SEP = forcePosix ? '/' : path.sep;
function toStyle(p) {
  return forcePosix ? p.replace(/\\/g, '/') : p;
}

function norm(p) {
  const resolved = path.resolve(p);
  return toStyle(resolved);
}

function shouldSkipDir(dirFullPath) {
  const base = path.basename(dirFullPath);
  if (SKIP_DIR_BASENAMES.has(base)) return true;

  const check = dirFullPath + path.sep; // ensure trailing sep for contains checks
  for (const frag of SKIP_PATH_FRAGMENTS) {
    if (check.includes(frag)) return true;
  }
  return false;
}

async function* walk(dir) {
  let entries;
  try {
    entries = await fsp.readdir(dir, { withFileTypes: true });
  } catch (e) {
    return;
  }
  for (const ent of entries) {
    const full = path.join(dir, ent.name);
    if (ent.isDirectory()) {
      if (!shouldSkipDir(full)) {
        yield* walk(full);
      }
    } else if (ent.isFile()) {
      yield full;
    }
  }
}

function isHeader(file) {
  const ext = path.extname(file).toLowerCase();
  return HEADER_EXTS.has(ext);
}

function q(p) {
  return `"${p}"`;
}

// Longest matching root that contains p
function findEnclosingRoot(p, rootsNorm) {
  let best = null;
  for (const r of rootsNorm) {
    if (p === r || p.startsWith(r + SEP)) {
      if (!best || r.length > best.length) best = r;
    }
  }
  return best;
}

// Yield dir and all parents up to (and including) rootBound
function* ancestorsWithin(dir, rootBound) {
  const seen = new Set();
  let current = dir.endsWith(SEP) ? dir.slice(0, -1) : dir;
  const rootClean = rootBound.endsWith(SEP) ? rootBound.slice(0, -1) : rootBound;

  while (true) {
    if (seen.has(current)) break;
    seen.add(current);
    yield current;

    if (current === rootClean) break;

    let next = toStyle(path.dirname(current));
    if (next === current) break;        // safety
    if (!next || next.length < rootClean.length) break;
    if (!next.startsWith(rootClean)) break;

    current = next;
  }
}

// ---------- Main ----------
(async function main() {
  const includeDirs = new Set();      // leaf include dirs (with headers)
  const expandedDirs = new Set();     // leaf + all parents
  const rootsNorm = roots.map(r => norm(r));

  const t0 = Date.now();
  let filesSeen = 0;

  for (const root of roots) {
    console.log(`[scan] ${root}`);
    for await (const file of walk(root)) {
      filesSeen++;
      if (isHeader(file)) {
        const fileN = norm(file);
        const dirN = norm(path.dirname(file));
        includeDirs.add(dirN);
      }
    }
  }

  // Expand each include dir up to its root
  for (const d of includeDirs) {
    const root = findEnclosingRoot(d, rootsNorm);
    if (root) {
      for (const anc of ancestorsWithin(d, root)) {
        expandedDirs.add(anc);
      }
    } else {
      // Fallback: if no root matched (shouldn't happen), just add the dir itself
      expandedDirs.add(d);
    }
  }

  // Final sorted list
  const dirList = Array.from(expandedDirs).sort();

  console.log(`[done] scanned files: ${filesSeen.toLocaleString()}`);
  console.log(`[done] leaf header dirs: ${includeDirs.size.toLocaleString()}`);
  console.log(`[done] total -I dirs (expanded): ${dirList.length.toLocaleString()}`);

  if (dryRun) {
    console.log('[dry] Not writing .rsp (use --out <file> to write)');
    return;
  }

  await new Promise((resolve, reject) => {
    const out = fs.createWriteStream(outFile, { encoding: 'utf8' });
    out.on('error', reject);
    out.on('finish', resolve);

    for (const d of dirList) {
      out.write(`-I ${q(d)}\n`);
    }
    out.end();
  });

  const ms = (Date.now() - t0).toLocaleString();
  console.log(`[write] ${outFile}`);
  console.log(`[time] ${ms} ms`);
})().catch(err => {
  console.error('Error:', err && err.stack || err);
  process.exit(1);
});
```

## Script to make a compile commands json for each of your projects source files to include a specified RSP
(.cpp, .h, and generated files will be cournted)

```javascript
/**
 * Generate compile_commands.json for a UE5 project so clangd/LSP can index it.
 *
 * Includes:
 *  - .cpp            -> ["clang++.exe", "@<rsp>", "<rel>"]
 *  - .h              -> ["clang++.exe", "-x", "c++", "@<rsp>", "<rel>"]
 *  - .generated.h    -> ["clang++.exe", "-x", "c++-header", "@<rsp>", "<rel>"]
 *
 * Scans the entire project root, skipping junk (Binaries/DerivedDataCache/Saved/Content/.git/etc).
 * Also pulls UHT-generated headers from Intermediate (any *.generated.h).
 */

const fs = require('fs');
const fsp = require('fs/promises');
const path = require('path');

const args = process.argv.slice(2);
if (!args.length) {
  console.error('Usage: node make-compile-commands.js <project_root> [--rsp <path>] [--out <file>] [--clang <exe>] [--win] [--dry]');
  process.exit(1);
}

function getFlag(name, fallback) {
  const i = args.findIndex(a => a === name || a.startsWith(name + '='));
  if (i === -1) return fallback;
  if (args[i].includes('=')) {
    return args[i].split('=').slice(1).join('=');
  }
  const v = args[i + 1];
  return (!v || v.startsWith('--')) ? fallback : v;
}
function hasFlag(name) { return args.includes(name); }

// positional: project root
const firstOpt = args.findIndex(a => a.startsWith('--'));
const projectRoot = path.resolve((firstOpt === -1 ? args : args.slice(0, firstOpt))[0]);

const rspPath = getFlag('--rsp', path.join(projectRoot, 'clangd_min.rsp'));
const outPath = getFlag('--out', path.join(projectRoot, 'compile_commands.json'));
const clangExe = getFlag('--clang', 'clang++.exe');
const keepWin = hasFlag('--win');
const dryRun = hasFlag('--dry');

const SKIP_DIR_BASENAMES = new Set([
  '.git', '.hg', '.svn', '.vs', '.idea', 'node_modules', '__pycache__',
  'Binaries', 'DerivedDataCache', 'Saved', 'Content'
]);

const SEP = keepWin ? '\\' : '/';
function toStyle(p) { return keepWin ? p.replace(/\//g, '\\') : p.replace(/\\/g, '/'); }
function normAbs(p) { return toStyle(path.resolve(p)); }
function relFromRoot(absPath) { return toStyle(path.relative(projectRoot, absPath)); }

async function* walk(dir) {
  let entries;
  try {
    entries = await fsp.readdir(dir, { withFileTypes: true });
  } catch {
    return;
  }
  for (const ent of entries) {
    const full = path.join(dir, ent.name);
    if (ent.isDirectory()) {
      const base = ent.name;
      if (SKIP_DIR_BASENAMES.has(base)) continue; // skip junk
      // Allow Intermediate because we need UHT headers, but we’ll filter by extension later
      yield* walk(full);
    } else if (ent.isFile()) {
      yield full;
    }
  }
}

// Filters
function isCpp(p) { return p.toLowerCase().endsWith('.cpp'); }
function isH(p) { return p.toLowerCase().endsWith('.h') && !p.toLowerCase().endsWith('.generated.h'); }
function isGeneratedH(p) { return p.toLowerCase().endsWith('.generated.h'); }

// Build one entry matching your example shape
function makeEntry(fileAbs, rel, kind /* 'cpp'|'h'|'generated-h' */) {
  const entry = {
    file: normAbs(fileAbs),
    directory: normAbs(projectRoot),
    arguments: []
  };

  if (kind === 'cpp') {
    entry.arguments = [
      clangExe,
      '@' + toStyle(rspPath),
      rel
    ];
  } else if (kind === 'h') {
    entry.arguments = [
      clangExe,
      '-x', 'c++',
      '@' + toStyle(rspPath),
      rel
    ];
  } else if (kind === 'generated-h') {
    entry.arguments = [
      clangExe,
      '-x', 'c++-header',
      '@' + toStyle(rspPath),
      rel
    ];
  }

  return entry;
}

(async function main() {
  console.log(`[scan] ${projectRoot}`);
  const entries = [];
  const seen = new Set(); // dedupe by absolute file path

  let scanned = 0, kept = 0;
  for await (const abs of walk(projectRoot)) {
    scanned++;

    const rel = relFromRoot(abs);
    const relStyled = rel; // already styled
    const absStyled = normAbs(abs);

    // Decide inclusion based on extension/type
    let kind = null;
    if (isCpp(abs)) kind = 'cpp';
    else if (isGeneratedH(abs)) kind = 'generated-h';
    else if (isH(abs)) kind = 'h';

    if (!kind) continue;

    // Optionally, keep project-root scoped only:
    // (We already walk inside projectRoot only.)

    if (seen.has(absStyled)) continue;
    seen.add(absStyled);

    entries.push(makeEntry(absStyled, relStyled, kind));
    kept++;
  }

  // Sort by file path for stability
  entries.sort((a, b) => a.file.localeCompare(b.file));

  console.log(`[done] scanned files: ${scanned.toLocaleString()}`);
  console.log(`[done] compile_commands entries: ${kept.toLocaleString()}`);
  if (dryRun) {
    console.log('[dry] Not writing file. Use --out <file> to write.');
    return;
  }

  await fsp.writeFile(outPath, JSON.stringify(entries, null, 2), 'utf8');
  console.log(`[write] ${outPath}`);
})().catch(err => {
  console.error('Error:', err && err.stack || err);
  process.exit(1);
});
```
