# Assembling the source
The following syntax is used. In order for the emulator to run the binary, it must be in dasm's form 3 format.
```bash
dasm <source> -f3 -o<output>.bin
```

It may be beneficial to ask dasm to be more verbose about anything it encounters adding the level 5 verbosity keyword:
```bash
dasm <source> -f3 -v5 -o<output>.bin
```

# Running the output
You can simply load the bin file from Stella's UI, but if running on the command-line you can also directly launch it right after assembling:
```bash
stella <output>.bin
```