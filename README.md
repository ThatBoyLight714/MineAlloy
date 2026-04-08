# MineAlloy

A Forge-based universal compatibility layer enabling Forge, NeoForge, Fabric, and Quilt mods to run together within a single Minecraft environment. Supports versions 1.20.1 through 26.1.

## Overview

MineAlloy extends the Forge modding ecosystem by implementing runtime bytecode transformation and API translation layers. Fabric and Quilt mods are loaded natively alongside Forge/NeoForge mods without requiring separate loader installations. The system intercepts mod initialization, remaps API calls, and resolves Mixin conflicts between loader implementations.

## Supported Loaders

- Forge (1.20.1)
- NeoForge (1.21.1 and above)
- Fabric (all supported versions)
- Quilt (via Fabric API compatibility)

## Version Support

Target range: Minecraft 1.20.1 through 1.26.1

Each version requires specific mappings and patch sets. Version-specific compatibility code is isolated using preprocessor directives.

## Architecture

MineAlloy operates in three layers:

1. **Loader Layer**: Forge/NeoForge instance manages game launch, obfuscation mappings, and core event bus
2. **Translation Layer**: Bytecode manipulator (ASM/Mixin) rewrites incoming mod bytecode to target Forge APIs
3. **Compatibility Layer**: Reimplemented Fabric/Quilt API interfaces mapped to Forge equivalents

## Technical Requirements

- Java 21 or higher
- Forge/NeoForge installer for target version
- Gradle 8.x build system
- Access to Mojang mappings for target version

## Building from Source

git clone https://github.com/ThatBoyLight714/MineAlloy.git
cd MineAlloy
./gradlew build

MIT License

Copyright (c) 2026 [ThatBoyLight714]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
