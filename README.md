# FoundIt – Smart Campus Lost & Found Management System

**A window-driven, GUI-based Lost & Found management application written in C.**

FoundIt helps students and campus staff record lost or found belongings and search existing reports through an interactive desktop interface. It runs as a native graphical window, uses standard C programming concepts alongside a GUI toolkit, and saves reports locally so they can be loaded again when the program restarts.

> **Project type:** Desktop GUI application  
> **Language:** C (C99 or later)  
> **GUI Framework:** Win32 API / GTK / Raylib *(update to match your library)*  
> **Storage:** Local binary file (`items.dat`)  
> **Dependencies:** C standard library + GUI toolkit

## Table of Contents

1. [Project Overview](#project-overview)
2. [Objectives](#objectives)
3. [Features](#features)
4. [Technology and C Concepts](#technology-and-c-concepts)
5. [Project Structure](#project-structure)
6. [Requirements](#requirements)
7. [Installation and Execution](#installation-and-execution)
8. [How to Use](#how-to-use)
9. [User Interface Layout](#user-interface-layout)
10. [Data Storage](#data-storage)
11. [Program Design](#program-design)
12. [Input Validation and Error Handling](#input-validation-and-error-handling)
13. [Testing Checklist](#testing-checklist)
14. [Current Limitations](#current-limitations)
15. [Future Enhancements](#future-enhancements)
16. [Viva Preparation](#viva-preparation)
17. [Credits](#credits)

## Project Overview

On a college campus, belongings such as wallets, ID cards, books, and electronic accessories can be misplaced. A manual lost-and-found register can make it difficult to locate relevant reports quickly.

**FoundIt** provides a simple digital record system through an interactive graphical user interface (GUI). Using buttons, text fields, dropdown menus, and scrollable tables, a user can report a lost or found item, view saved reports, and search by item name, category, or location. Reports are written to a local file and loaded when the application starts.

**Important:** This is a **desktop GUI-based application**, not a website or command-line terminal script. It runs locally on your operating system without requiring HTML, CSS, a web browser, or an internet connection.

## Objectives

- Create an intuitive, user-friendly GUI lost-and-found system.
- Practice C programming and event-driven GUI development through a realistic campus problem.
- Organize item information with `struct` and arrays.
- Implement modular operations using functions and UI event callbacks.
- Search stored records dynamically without case sensitivity.
- Preserve records between program runs using file handling.

## Features

| Feature | Description |
| --- | --- |
| Report Lost Item | Submit a report for a missing belonging via a form dialog/tab. |
| Report Found Item | Submit a report for an item that has been found via a form dialog/tab. |
| View All Items | Display saved reports in a scrollable table/list view, newest first. |
| Live / Filtered Search | Filter reports by item name, category, or location, ignoring letter case. |
| Automatic Report IDs | Assign an ID based on the highest currently loaded ID. |
| Persistent Storage | Append records to `items.dat` and reload them at startup. |
| Input Validation | Display popup alerts for empty required fields or invalid selections. |
| Storage Limit | Store up to 500 reports in memory. |

### Supported categories

1. Electronics
2. Books
3. Accessories
4. ID Cards
5. Other

Each report contains an ID, report type (`Lost` or `Found`), item name, category, location, and description.

## Technology and C Concepts

**Technology:** C language, event-driven GUI widgets, and binary file storage.

| C / GUI concept | Application in FoundIt |
| --- | --- |
| Structures | `Item` groups the fields of each report. |
| Arrays | `items[MAX_ITEMS]` holds loaded reports in memory. |
| Functions & Callbacks | Separate UI rendering, button click handlers, searching, and storage tasks. |
| Event Loop | Keep the application window responsive to user clicks and keystrokes. |
| `switch` and `if` | Handle widget events, button IDs, and validation checks. |
| Strings | Store and render names, locations, categories, and descriptions in UI controls. |
| Pointers | Pass item addresses and widget handles to helper functions. |
| File handling | Use `fopen`, `fread`, `fwrite`, and `fclose`. |
| Character handling | Use `tolower` for case-insensitive search. |

## Project Structure

```text
FoundIt/
├── FoundIt_GUI.c        # Complete GUI-based C source code
├── README.md            # Project documentation
└── items.dat            # Created automatically after a successful report
