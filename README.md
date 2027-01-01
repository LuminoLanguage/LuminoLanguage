<p align="center"><img src="https://raw.githubusercontent.com/LuminoLanguage/Lumino-Programming-Language/main/vscode-extension/images/logo.png" alt="Lumino logo" width="100"></p>

# Lumino Programming Language

Lumino is a lightweight, general-purpose programming language featuring a native runtime, an optimized virtual machine (LumVM), and an integrated package manager (LPM).

![Stable version](https://img.shields.io/badge/stable-2.6.3-228B22) ![Runtime](https://img.shields.io/badge/runtime-C%2B%2B23-2457A7)
***
## Example

```Lumino
addm //Console//
Console.init()
function main(;return:(int)):{
    Console.println("Hello, Lumino!")
    return 0
}
main()
```
```Terminal
Hello, Lumino!
[Lumino] Exit code: 0
```
***
## General Benchmarks

Platform: Windows x64<br>
Unit: milliseconds (ms)<br>
Method: Median of 7 runs, identical workloads, no JIT.

*R7 and Perf-R2 are experimental builds, not stable releases.*


| Test | Lumino 2.6.4 R7 | Python 3.15.0 | Node.js 26.15.0 |
| :--- | :---: | :---: | :---: |
| Recurrence | 2.472 | 28.477 | 3.361 |
| Branches | 1.206 | 6.410 | 1.834 |
| Function calls | 3.415 | 27.960 | 4.236 |
| Arrays | 1.579 | 7.644 | 1.892 |
| Sorting | 0.827 | 2.608 | 2.358 |
| Strings | 0.332 | 2.509 | 2.293 |
| Sieve | 0.489 | 0.518 | 0.535 |
| Matrix | 0.231 | 0.581 | 0.359 |
| GCD | 0.665 | 2.265 | 0.503 |
| Binary search | 1.115 | 2.930 | 1.420 |
| Graph traversal | 3.237 | 0.347 | 0.474 |
| Stack | 0.822 | 3.401 | 0.833 |
| **Total** | **16.422** | **85.778** | **20.868** |

| Test | Lumino (OLCompile 0.9 Perf-R2) | C23 (GCC 16.2.0) | Rust (rustc 1.100.1) |
| :--- | :---: | :---: | :---: |
| Recurrence | 0.894 | 0.807 | 0.733 |
| Branches | 0.271 | 0.189 | 0.165 |
| Function calls | 1.047 | 0.987 | 0.979 |
| Arrays | 0.500 | 0.442 | 0.469 |
| Sorting | 0.368 | 0.960 | 0.221 |
| Strings | 0.410 | 0.090 | 0.050 |
| Sieve | 0.131 | 0.078 | 0.076 |
| Matrix | 0.043 | 0.018 | 0.018 |
| GCD | 0.369 | 0.293 | 0.240 |
| Binary search | 0.347 | 0.429 | 0.245 |
| Graph traversal | 0.072 | 0.028 | 0.024 |
| Stack | 0.252 | 0.186 | 0.190 |
| **Total** | **4.729** | **4.517** | **3.436** |

## Runtime and Compiler

#### Lumino runs on a virtual machine and also features its own AOT compiler, OLCompile, which generates native x86-64 executables with LLVM.

Runtime:<br>
`lumino example.lmno`

Compiler:<br>
`olcompile example.lmno -O3 -o example.exe`

## Use Lumino
#### Lumino source code's extension is `.lmno`.<br><br>
In the Terminal: <br>
```Terminal
user@host:~$ echo "from #Console# use {Console.println('Hello, World')}" > example.lmno
user@host:~$ lumino example.lmno
```

You can also edit Lumino files with <a href="LLE-install.ps1" download>LLE</a> or <a href="lumino-2.6.4.vsix" download>VSCode's VSIX</a>.

Windows:
```
curl.exe --fail --location "https://luminolanguage.github.io/installer.ps1" --output "$env:TEMP\install-runtime.ps1"; if ($LASTEXITCODE -eq 0) { powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\install-runtime.ps1" }
```
Linux:
```
mkdir -p "$HOME/.local/opt/lumino-2.6.4" &&
curl --fail --location "https://github.com/JJCookieLabs-Group/LuminoLanguage/releases/download/v2.6.4/lumino-runtime-linux-x64.zip" -o /tmp/lumino-runtime.zip &&
unzip -o /tmp/lumino-runtime.zip -d "$HOME/.local/opt/lumino-2.6.4" &&
chmod +x "$HOME/.local/opt/lumino-2.6.4/"{lumino,lpm} &&
export PATH="$HOME/.local/opt/lumino-2.6.4:$PATH"
```
macOS:
```
brew install cmake boost curl openssl@3 ninja pkg-config &&
git clone --depth 1 -b native-macos-2.6.2 https://github.com/JJCookieLabs-Group/LuminoLanguage.git lumino-macos &&
cd lumino-macos &&
export PKG_CONFIG_PATH="$(brew --prefix curl)/lib/pkgconfig:$(brew --prefix openssl@3)/lib/pkgconfig" &&
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_DEPLOYMENT_TARGET=15.0 -DCMAKE_PREFIX_PATH="$(brew --prefix boost)" &&
cmake --build build --parallel 1 &&
cmake --install build --prefix "$HOME/.local/opt/lumino-macos" &&
export PATH="$HOME/.local/opt/lumino-macos:$PATH"
```


***

- **[Official website](https://luminolanguage.github.io/)** · [Documentation](https://luminolanguage.github.io/docs/) · [Playground](https://luminolanguage.github.io/playground/)
- [Download Lumino](https://luminolanguage.github.io/download/)
- [Language repository](https://github.com/LuminoLanguage/Lumino-Programming-Language)
- [Package registry](https://github.com/LuminoLanguage/LuminoPackageRegistry)
- [Development repository](https://github.com/JJCookieLabs-Group/LuminoLanguage)
- [Discord Server](https://discord.gg/2KMkxWewv)
