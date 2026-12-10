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

## Cartographie BPMN détaillée

Le document [`.bpmn-navigator/ram-tools-code-structure.bpmn`](.bpmn-navigator/ram-tools-code-structure.bpmn) contient un index de navigation non exécutable et un processus par fonction. Les diagrammes représentent désormais les décisions, boucles, sorties anticipées et retours, en particulier dans `Open_process`, `getRegion`, `Search_ram` et les deux routines de gestion des registres de débogage.

### Points techniques repérés par l’analyse statique

- Les commentaires de contrôle de bornes dans `bytes-tools.cpp` ne correspondent pas à des vérifications effectives dans les fonctions concernées.
- `Open_process` ne contrôle pas explicitement `INVALID_HANDLE_VALUE` et ne ferme pas le snapshot avec `CloseHandle`.
- `getRegion` peut retourner une structure `info` non initialisée si la première requête échoue.
- `Search_ram` ignore le résultat de `ReadProcessMemory`, ne valide pas `len` et scanne une taille fixe sans tenir compte du nombre d’octets réellement lus.
- Les retours de `SetThreadContext` et `ResumeThread` ne sont pas vérifiés.

Ces points sont des constats statiques à examiner ; aucun comportement n’a été exécuté sur un processus Windows.
