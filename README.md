# Bash DBMS — Database Management System in Bash

An interactive, menu-driven database management system built entirely with Bash shell scripts on Linux.

## Tech stack

Bash · Linux shell scripting

## Features

- Create, list, connect to and delete databases
- Create, list and drop tables
- Insert, select, update and delete rows

Each operation is a standalone script (for example `createDB.sh`, `createTable.sh`, `insertTable.sh`), driven from the main menus in `DBMainMenu.sh` and `TablesMainMenu.sh`. Data is stored under the `databases/` directory.

## Getting started

```bash
git clone https://github.com/toka-farid/BashProject-DBMS.git
cd BashProject-DBMS
chmod +x *.sh
./DBMainMenu.sh
```

Follow the on-screen menus to manage databases and tables from the terminal.
