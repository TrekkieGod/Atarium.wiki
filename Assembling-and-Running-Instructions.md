# Assembling the source
The following syntax is used. In order for the emulator to run the binary, it must be in dasm's form 3 format.
```bash
dasm <source> -f3 -o<output>.bin
```

It may be beneficial to ask dasm to be more verbose about anything it encounters adding the level 5 verbosity keyword:
```bash
dasm <source> -f3 -v5 -o<output>.bin
```