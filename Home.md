Geometry Dash Version Control
======

NAME
----
Gdvc - Git for Geometry Dash levels 

SYNOPSIS
--------
```
gdvc [-v | --version] [-p | --path]
     <command> [<args>]
```

DESCRIPTION
-----------
Gdvc is a fast CLI interface for managing versions of your Geometry Dash levels using Git syntax.

OPTIONS
-------
```
-v | --version
	Prints the version of Gdvc.
```

```
-p | --path
	Prints the path to the `gdvc.exe` file in the file system.
```

Example
-------
```bash
# Initialization of a level for Gdvc.
gdvc init

# Create a commit.
gdvc commit -m "Initial commit"

# Diff between the last commit and the current level.
gdvc diff

# Roll back the level to the last commit.
gdvc rollback HEAD
```