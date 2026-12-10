# C++ Tools

This repository contains memory and byte manipulation utility functions implemented in C++.

## Files

- **`bytes-tools.cpp`**: Endianness swapping and data extraction routines for 16-bit and 32-bit integers and IEEE 754 floating-point values from byte buffers.
- **`ram-tools.cpp`**: Windows process memory reading, memory region querying (`VirtualQueryEx`), pattern searching across process RAM, and hardware breakpoint thread management.

## Compilation & Usage

These utilities are targeted for Windows environment APIs (`windows.h`, `tlhelp32.h`).

## 🌐 Live Demo

[![Open Web Workbench](https://img.shields.io/badge/🚀_Open_Web_Workbench-blue?style=for-the-badge)](https://mohamedgh.github.io/RAM_Tools/)

## Cartographie BPMN détaillée

Le document [`.bpmn-navigator/ram-tools-code-structure.bpmn`](.bpmn-navigator/ram-tools-code-structure.bpmn) présente un index de navigation non exécutable et un processus détaillé par fonction (13 fonctions/méthodes). Les processus représentent les étapes métier, les décisions, les sorties anticipées et les retours de boucle. Les appels vers les API Windows et la bibliothèque standard sont décrits comme tâches de service ; les appels non résolus ne sont pas présentés comme des liens internes garantis.

Le modèle publié contient **14 processus**, **14 passerelles exclusives** et **120 flux de séquence**. Les flux de retour matérialisent les itérations, notamment l’énumération des processus, le parcours des régions mémoire, le traitement des threads et les boucles imbriquées de recherche de motif.

### Points techniques repérés par l’analyse statique

- Les commentaires de contrôle de bornes dans `bytes-tools.cpp` ne correspondent pas à des vérifications effectives dans les fonctions concernées.
- `Open_process` ne contrôle pas explicitement `INVALID_HANDLE_VALUE` et ne ferme pas le snapshot avec `CloseHandle`.
- `getRegion` peut retourner une structure `info` non initialisée si la première requête échoue.
- `Search_ram` ignore le résultat de `ReadProcessMemory`, ne valide pas `len` et scanne une taille fixe sans tenir compte du nombre d’octets réellement lus.
- Les retours de `SetThreadContext` et `ResumeThread` ne sont pas vérifiés.

Ces éléments sont des constats statiques à examiner, pas des corrections appliquées au code C++. Aucune opération mémoire Windows n'a été exécutée.
