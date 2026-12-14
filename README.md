# CMake import std
A demonstration of import std in Visual Studios, VS Code, and from command line. Works with MSVC, Clang & GCC.

## Setup
- Install and/or update Visual Studios to version 17.14.47 (help -> about should show ``Version 17.14.47 (December 2026)`` or newer)
- In the visual studios installer, modify visual studios 2022, under workloads -> desktop development with C++ -> optional -> ensure you have ``C++ CMake tools for Windows`` installed
- Install and/or update CMake to version 4.5.1 (from powershell, ``cmake --version`` should print ``4.5.1`` or newer*)
- Install and/or update Ninja to version 1.13.2 (from powershell, ``ninja --version`` should print ``1.13.2`` or newer)
- Run ``git clone https://github.com/TheNitesWhoSay/cmake_import_std.git``

Older versions may not work or may require different CMake setups.

## Visual Studios
- Right click in the cmake_import_std folder and open with visual studios
- Wait for CMake generation to finish
- Hit f5, the program should compile, run and print ``Hello import std!``

## Visual Studios Code
- Open the cmake_import_std folder in visual studios code
- Hit the build button in the bottom left, select visual studios 2022 x86
- Hit the play button in the bottom left, project should build, run and print ``Hello import std!`` to the terminal

## Powershell
- Open powershell to the cmake_import_std folder
- Run ``mkdir build``, ``cd build``, ``cmake ../``, and finally ``cmake --build .``
- Run ``./Debug/import_std.exe``, it should print ``Hello import std!``

## Results
### Visual Studios
<img width="1115" height="905" alt="image" src="https://github.com/user-attachments/assets/673eb361-1d42-49e6-ad58-b86aa31f88e0" />

### Visual Studios Code
<img width="2292" height="1329" alt="image" src="https://github.com/user-attachments/assets/fbeb1d3e-bc72-4765-963f-2929771af626" />

### Powershell
<img width="1217" height="622" alt="image" src="https://github.com/user-attachments/assets/a02d374e-78a5-44a5-ad83-24836736159e" />

### Windows Clang
<img width="1213" height="731" alt="image" src="https://github.com/user-attachments/assets/283bf36f-6a3e-4e98-90da-09009a9678e9" />

### Linux GCC
<img width="885" height="385" alt="image" src="https://github.com/user-attachments/assets/90af3b3c-4d0e-47e7-8eba-a103281b36c6" />

### Linux Clang
<img width="937" height="388" alt="image" src="https://github.com/user-attachments/assets/fd595853-f7a1-4379-8782-8c9edb261a9b" />
