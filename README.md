# smash: a small Unix shell in C++

A simplified Unix shell written for an Operating Systems course. It runs on Linux and talks to the kernel through system calls.

## Features
- Built-in commands: `chprompt`, `showpid`, `pwd`, `cd` (including `cd -`), `jobs`, `fg`, `kill`, `quit [kill]`, `alias`, `unalias`, `whoami`
- External programs, in the foreground or in the background with `&`
- Job list for background processes
- Output redirection (`>`, `>>`) and pipes (`|`, `|&`)
- Ctrl+C handling for the foreground process

## Build and run
```bash
g++ -std=c++11 smash.cpp signals.cpp Commands.cpp -o smash
./smash
```

## Example
```
smash> sleep 100 &
smash> jobs
[1] sleep 100 &
```

## Known issues
- Wildcard commands such as `ls *.txt` fail.
- `listdir` and `netinfo` have code but are not connected to the command parser.
- Ctrl+C sends `SIGINT` to the foreground process rather than `SIGKILL`.
