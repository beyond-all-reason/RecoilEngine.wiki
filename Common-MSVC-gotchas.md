# !archiveData.empty() assertion failure

## The cause

Missing unitsync.dll prevents the engine directory from being treated as data directory.
Happens on full clean up of the project.

## Solution

Copy over unitsync.dll from somewhere else

# Crash in 7zAlloc.c, 7z linker warnings

## Actuality

**No longer relevant** 

## The cause

Conflicting 7z symbols from pr-d and spring itself

## W/A

Comment out `set(archiveslib pr-7z)` in ./tools/pr-downloader/src/CMakeLists.txt