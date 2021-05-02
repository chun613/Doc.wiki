Types for writing a maintainable shell script. 

## Debugging script
### Types of debug mode
* `-v` -> verbose, show all lines in script while they are read. 
* `-n` -> no execution, for syntax checking.
* `-x` -> execution trace, display all commands and their arguments while they are executed. 

### How to use it
1. Include it in the shebang line / first line
```bash
#!/bin/sh option(s)

Example:
#!/bin/sh -x -e -v
echo "Hello World"
```

2. Invoke shell with debugging options 
```bash
$ shell option(s) script_name argument ... 

Example:
$ /bin/sh -x test.sh
```

3. Use set command 
```bash
set option 

Example:
#!/bin/sh

# to enable 
set -x 

# to disable
set +x 
```