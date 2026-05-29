# Gdvc-(Init)
## Name

gdvc-init - Initializes a level for Gdvc

## Synopsis
```
gdvc init [-q | --quiet]
```

## Description

Modifies your level's string and changes the unused in-game key `kA26` which stores a special value, allowing Gdvc to locate the working directory on your PC.

## Options

```
-q | --quiet
	Only print error and warning messages; all other output will be suppressed.
```

## Warning (for devs)

Since Gdvc uses the `kA26` key, ensure your program does not conflict with Gdvc. A program could theoretically use the entire range of numbers for `kA26` which stores an int value (i32).