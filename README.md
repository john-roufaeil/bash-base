# bash-base

A file-based database management system written in Bash. Databases are directories, tables are files, and everything is managed through an interactive command-line menu.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)

## Features

- **Database management:** create and delete databases
- **Table management:** create, update and delete tables with custom columns
- **CRUD operations:** insert, select, update and delete records
- **Data integrity:** column type validation and primary key constraints
- **Lightweight:** plain-text storage, using only Bash and standard Unix utilities

## How It Works

bash-base maps database concepts onto the filesystem:

| Database concept | Implementation |
|---|---|
| Database | Directory |
| Table | File |
| Record | Line in a table file |
| Queries and updates | Bash with `awk`, `sed` and `grep` |

## Getting Started

```sh
git clone https://github.com/john-roufaeil/bash-base.git
cd bash-base
chmod +x src/main.sh
./src/main.sh
```

## Usage

1. Create a database, or select an existing one
2. Create a table by defining its columns, their types and the primary key
3. Insert, view, update or delete records from the table menu
4. Drop tables or databases when you no longer need them
