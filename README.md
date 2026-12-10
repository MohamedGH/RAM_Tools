# C++ Tools

This repository contains memory and byte manipulation utility functions implemented in C++.

## Files

- **`bytes-tools.cpp`**: Endianness swapping and data extraction routines for 16-bit and 32-bit integers and IEEE 754 floating-point values from byte buffers.
- **`ram-tools.cpp`**: Windows process memory reading, memory region querying (`VirtualQueryEx`), pattern searching across process RAM, and hardware breakpoint thread management.

## Compilation & Usage

These utilities are targeted for Windows environment APIs (`windows.h`, `tlhelp32.h`).

## 🌐 Live Demo

[![Open Web Workbench](https://img.shields.io/badge/🚀_Open_Web_Workbench-blue?style=for-the-badge)](https://mohamedgh.github.io/RAM_Tools/)

## Cartographie BPMN générée

Une cartographie navigable des fonctions C++ est disponible dans [`.bpmn-navigator/ram-tools-code-structure.bpmn`](.bpmn-navigator/ram-tools-code-structure.bpmn). Elle a été construite après analyse AST Clang des fichiers `bytes-tools.cpp` et `ram-tools.cpp` : **13 définitions de fonctions/méthodes**, **5 décisions**, **8 boucles** et **28 appels détectés**. Le document comprend un index et un processus par fonction. Les appels vers les API Windows/STL et les symboles dépendant des en-têtes absents restent des appels non résolus ; il s'agit d'une cartographie statique, pas d'une exécution du programme.
