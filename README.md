# Archive Management System

A file archiver written in C/C++ for Windows. It packs files and whole folders into a single `.dsp` archive and compresses each file with an LZSS compressor we wrote from scratch, without any compression libraries.

This was a team project. The original repository is [Tree872/Archive-management-system](https://github.com/Tree872/Archive-management-system). My part was the console tree view that prints an archive's contents as a folder tree (see [My contribution](#my-contribution)).

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Windows](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-2022-5C2D91?logo=visualstudio&logoColor=white)

<!-- Screenshot: console output of an archive run and the tree view -->
<!-- ![Console output](docs/screenshots/console.png) -->

## Features

- Create and open `.dsp` archive files with a small binary header that tracks the number of entries.
- Add single files. Each file is read in 128 KB chunks, compressed and appended to the archive.
- Add whole folders recursively using the Win32 `FindFirstFile` / `FindNextFile` API.
- Every entry has a header with its path, original size, stored size and flags for file/folder, compressed and encrypted.
- LZSS compression and decompression (decoding is still being tested on larger inputs).
- A tree view that prints archive paths like the `tree` command.

## How the compression works

The compressor is a custom LZSS implementation:

- 4 KB sliding window, with matches between 3 and 18 bytes long.
- A hash map from 3-byte substrings to their positions in the window, so finding matches is fast.
- Each match is packed into a 16-bit token: 12 bits for the offset and 4 bits for the length.
- A flag byte comes before every group of 8 items and marks each one as a literal byte or a match.
- Inputs too small to compress are stored as-is with a "no compression" flag.

## Archive format

```
+----------------------+
| ArchiveHeader        |  entryCount
+----------------------+
| EntryHeader          |  path, originalSize, storedSize,
|                      |  isFile, isCompressed, isEncrypted
| compressed data ...  |
+----------------------+
| EntryHeader          |
| compressed data ...  |
+----------------------+
| ...                  |
```

## My contribution

I built the **ConsoleIO** module, which turns a flat list of archive paths into a tree and prints it:

```
ROOT
+-- src
|   +-- main.c
|   `-- utils
|       +-- helpers.c
|       `-- io.c
+-- include
|   `-- main.h
+-- README.md
`-- docs
    `-- usage.txt
```

- `createNode` / `addPath` split each path on `/` and insert it into an n-ary tree, reusing folders that already exist.
- `printTree` walks the tree recursively and builds the branch prefixes as it goes.
- `freeTree` releases all nodes recursively.
- It uses the safe string functions on MSVC (`strncpy_s`) and falls back to standard C on other compilers.

This code is on the `patch-1`, `patch-2` and `patch-3` branches (`ConsoleIO.cpp`, `ConsoleIO.h` and the demo in `main.cpp`).

## Tech stack

- C / C++17
- Win32 API for walking folders
- C++ STL (`unordered_map`, `queue`) in the compressor
- Visual Studio 2022 (MSVC v143), x86 and x64 builds

## Building and running

1. Clone the repo:
   ```bash
   git clone https://github.com/Happytyagi1/Archive-management-system.git
   ```
2. Open `Archive management system.sln` in Visual Studio 2022.
3. Choose a configuration (Debug or Release, x64) and build with **Ctrl+Shift+B**.
4. Run with **Ctrl+F5**. `main.cpp` creates `test_archive.dsp` and adds a sample file to it, printing the compression results for each chunk.

`TestDir/` contains a sample text file for testing.

## Project structure

```
Archive.h / Archive.cpp         archive creation and adding files and folders
Compression.h / Compression.cpp LZSS encoder and decoder
ConsoleIO.h / ConsoleIO.cpp     tree view of archive paths
main.cpp                        demo entry point
TestDir/                        sample input
```

## Status and next steps

This is still a work in progress. Planned next steps are extracting files from an archive, more testing of the decoder on large inputs, and encryption (the header already has a flag for it).

## Credits

- Archive format and LZSS compression: [Tree872](https://github.com/Tree872)
- Console tree view: [Happy Tyagi](https://github.com/Happytyagi1)
