+++
date = '2025-08-31T14:19:45-07:00'
draft = false 
title = 'Clangd_Min_RSP'
+++

```
-std=c++20

#@"C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/ue5_plus_project.rsp"

# 🔑 force-includes (must be these two)
-include "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Intermediate/Build/Win64/x64/PrimevalHorizonEditor/Development/UnrealEd/SharedPCH.UnrealEd.Project.NoValFmtStr.ValApi.Cpp20.InclOrderUnreal5_3.h"
-include "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Intermediate/Build/Win64/x64/UnrealEditor/Development/PrimevalHorizon/Definitions.PrimevalHorizon.h"

-include "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Intermediate/Build/Win64/x64/PrimevalHorizonEditor/Development/UnrealEd/SharedPCH.UnrealEd.Project.NoValFmtStr.ValApi.Cpp20.InclOrderUnreal5_3.h"
-include "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Intermediate/Build/Win64/x64/UnrealEditor/Development/PrimevalHorizon/Definitions.PrimevalHorizon.h"
-include "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/CoreUObject/Public/UObject/Object.h"
-include "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/CoreUObject/Public/UObject/UObjectGlobals.h"
-include "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/CoreUObject/Public/UObject/ObjectMacros.h"
-include "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/ClangdSubHeaders.h"
-include "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/CoreUObject/Public/UObject/Object.h"

# 📚 includes (minimal but sufficient)
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/Core/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/CoreUObject/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/Engine/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public"
-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Source/PrimevalHorizon/Public"
-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Source"
-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Intermediate/Build/Win64/UnrealEditor/Inc"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Intermediate/Build/Win64/UnrealEditor/Inc"

# 🧱 build macros (Development Editor baseline)
-DUE_BUILD_DEBUG=0
-DUE_BUILD_DEVELOPMENT=1
-DUE_BUILD_TEST=0
-DUE_BUILD_SHIPPING=0
-DWITH_ENGINE=1
-DWITH_EDITOR=1
-DUE_EDITOR=1
-DWITH_UNREAL_DEVELOPER_TOOLS=1
-DWITH_PLUGIN_SUPPORT=1
-DIS_MONOLITHIC=0
-DIS_PROGRAM=0

-fexceptions
-DPLATFORM_EXCEPTIONS_DISABLED=0
-ferror-limit=0

# MS compadibility
--target=x86_64-pc-windows-msvc
-fms-compatibility
-fms-compatibility-version=19.43
-fms-extensions
-fdelayed-template-parsing
-D_MSC_VER=1943
-D_MSC_FULL_VER=194334808
-DWIN32 -D_WIN32 -DWIN64 -D_WIN64
-DUNICODE -D_UNICODE -DNOMINMAX -D_HAS_EXCEPTIONS=1
-Wno-microsoft -Wno-unknown-pragmas -Wno-microsoft-template

# Unreal error suppression
-Wno-pragma-once-outside-header
-Wno-invalid-offsetof
-Wno-undefined-inline
-Wno-macro-redefined
-Wno-undef
-Wno-expansion-to-defined
-Wno-unused-macros
-Wno-invalid-noreturn
-Wno-tautological-constant-out-of-range-compare
-Wno-missing-field-initializers
-Wno-gnu-zero-variadic-macro-arguments
-Wno-gnu-empty-initializer
-DUCLASS(x)=
-DGENERATED_BODY()=
-DGENERATED_UCLASS_BODY()=
-DGENERATED_STRUCT_BODY()=
-DDECLARE_CLASS(x,y,z,a,b,c)=
-DDECLARE_SERIALIZER(x)=
-Wno-class-conversion
-Wno-user-defined-warnings
-Wno-invalid-offsetof
-Wno-inaccessible-base
-Wno-invalid-offsetof
-Wno-delete-non-abstract-non-virtual-dtor
-Wno-non-virtual-dtor
-Wno-undefined-inline
-Wno-expansion-to-defined
-Wno-invalid-constexpr
-Wno-error=invalid-offsetof
-Wno-error=inaccessible-base

-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Source/PrimevalHorizon"
-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Source/PrimevalHorizon/Core"
-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Source/PrimevalHorizon/Tests"

-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/InputCore/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/HeadMountedDisplay/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/Networking/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/UMG/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/Slate/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/SlateCore/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/Json/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/JsonUtilities/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/RHI/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/RenderCore/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/NavigationSystem/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/AnimGraphRuntime/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/AIModule/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/Net/Core/Public"

-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/FX/Niagara/Source/Niagara/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Online/OnlineSubsystem/Source/OnlineSubsystem/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Online/OnlineSubsystemSteam/Source/OnlineSubsystemSteam/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Experimental/Mover/Source/Mover/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Experimental/PoseSearch/Source/PoseSearch/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Experimental/Iris/Source/IrisCore/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Runtime/GameplayMessageRouter/Source/GameplayMessageRuntime/Public"

-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Plugins/gascompanion/Source/gascompanion/Public"
-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Plugins/GASCompanion/Source/GASCompanion/Public"
-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Plugins/ImGui/Source/ImGui/Public"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Developer/ImGui/Source/ImGui/Public"

-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/GameplayTags/Public"

-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/GameplayTags/Classes"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Source/Runtime/GameplayTags/Private"

-I "C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH/Intermediate/Build/Win64/UnrealEditor/Inc/PrimevalHorizon/UHT"

# Engine module generated headers (UHT)
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Intermediate/Build/Win64/UnrealEditor/Inc/CoreUObject/UHT"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Plugins/Runtime/GameplayAbilities/Intermediate/Build/Win64/UnrealEditor/Inc/GameplayAbilities/UHT"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Intermediate/Build/Win64/UnrealEditor/Inc/GameplayTags/UHT"
-I "C:/Program Files/Epic Games/UE_5.5/Engine/Intermediate/Build/Win64/UnrealEditor/Inc/GameplayTasks/UHT"
```
