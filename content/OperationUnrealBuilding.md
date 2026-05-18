+++
date = '2025-08-31T16:49:01-07:00'
draft = false 
title = 'OperationUnrealBuilding'
+++
This section represents my attempt to get the LSP to work with the database via the UE5 commands. Unreal comes with commands to Build the compile commands json file. That file is required inorder to make the LSP (clang) aware of your projects enviroment.
# Lead
Use this command 
```
"C:\Program Files\Epic Games\UE_5.5\Engine\Binaries\DotNET\UnrealBuildTool\UnrealBuildToo l.exe" -mode=GenerateClangDatabase -project="C:\Users\antho\Desktop\AnthonysFolder\Games\pvh_landing\div\03\PVH\PrimevalHorizon.uproject" -game -engine -Out putDir="C:\Users\antho\Desktop\AnthonysFolder\Games\pvh_landing\div\03\PVH" PrimevalHorizonEditor Development Win64
```
to make a compile commands json file. So far, this site mostly went over how to make your own compile command json file but if epic games has there own command to do it, chances are, it will fully work.

