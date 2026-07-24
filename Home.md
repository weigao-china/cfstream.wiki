# cfstream Wiki

> 中文版：[首页](Home-zh-CN)

Welcome to the official wiki for **cfstream**.

`cfstream` is a lightweight C/C++ header-only library designed to make file input and output redirection easier. It provides simple interfaces for redirecting standard streams, using independent C++ file streams, and querying the current library version.

This wiki contains detailed documentation, usage guides, API references, examples, and version history for the project.

## Project Overview

cfstream currently provides two header files:

| File | Language | Description |
|---|---|---|
| `cfs.hpp` | C++ | C++ interface with namespace support and independent `cfs::cin` / `cfs::cout` |
| `cfs.h` | C | C interface for simple standard input and output redirection |

The library is intended for scenarios such as:

- competitive programming
- local file-based testing
- handling large amounts of input
- small C/C++ projects that need lightweight stream helpers

## Current Version

Current version: **1.4.0**   We are updating wiki for this version now.The current wiki supports version 1.3.0

For detailed changes between versions, see:

- [Version History](Version-History)

## Documentation Guide

If you are new to cfstream, start here:

- [Getting Started](Getting-Started)

For language-specific usage:

- [Cpp Usage](Cpp-Usage)
- [C Usage](C-Usage)

For complete function documentation:

- [API Reference](API-Reference)

For practical code samples:

- [Examples](Examples)

For common questions and troubleshooting:

- [FAQ](FAQ)

## Quick Links

- [Repository](https://github.com/weigao-china/cfstream)
- [Releases](https://github.com/weigao-china/cfstream/releases)
- [Issues](https://github.com/weigao-china/cfstream/issues)

## Notes

The README is designed to provide a quick introduction to the project, while this wiki provides more detailed documentation.

If you only want to quickly understand what cfstream is, read the repository README first.  
If you want to learn how every function works, continue reading this wiki.