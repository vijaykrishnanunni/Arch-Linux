# Linux and Makefile Commands for RTL Verification

## 1. Linux Commands

| Command | Purpose |
|---------|---------|
| `cat file.sv` | Display entire file |
| `cat -n file.sv` | Display file with line numbers |
| `cat -A file.sv` | Display hidden characters |
| `head -20 file.sv` | Display first 20 lines |
| `tail -20 file.sv` | Display last 20 lines |
| `less file.sv` | Scroll through file |
| `grep "module" file.sv` | Search for module |
| `grep -n "always_ff" file.sv` | Search with line numbers |
| `grep -rn "fifo_tx_data" rtl/` | Search recursively through RTL |
| `wc -l file.sv` | Count newline characters |
| `diff file1.sv file2.sv` | Compare two files |
| `echo $?` | Display previous command's exit status |

## 2. Makefile Commands

| Command | Function |
|---------|----------|
| `make` | Execute the default target |
| `make lint` | Execute the lint target |
| `make -n lint` | Preview the lint command |
| `make -f Makefile.new lint` | Execute lint using Makefile.new |
| `make -n -f Makefile.new lint` | Preview lint using Makefile.new |
| `make -j4` | Run up to four jobs in parallel |
| `make -B` | Force targets to rebuild |
| `make -s` | Hide executed command lines |
| `make clean` | Execute the clean target, if defined |

## 3. Make Options

| Option | Meaning |
|--------|---------|
| `-f` | Specify the Makefile to use |
| `-n` | Dry run without executing commands |
| `-j` | Enable parallel execution |
| `-B` | Force rebuilding of targets |
| `-s` | Silent mode |

## 4. SED Commands

| Command | Function |
|---------|----------|
| `sed -n '1p' file.sv` | Print first line |
| `sed -n '10p' file.sv` | Print line 10 |
| `sed -n '10,20p' file.sv` | Print lines 10 to 20 |
| `sed -n '1,100p' file.sv` | Print first 100 lines |
| `sed -n '100,$p' file.sv` | Print line 100 to the end |
| `sed -n '$p' file.sv` | Print last line |

### SED Syntax

```bash
sed -n '1,100p' rtl/apb_uart_sv.sv
```

| Component | Meaning |
|-----------|---------|
| `sed` | Stream editor |
| `-n` | Disable automatic printing |
| `1` | Starting line |
| `100` | Ending line |
| `p` | Print selected lines |
| `rtl/apb_uart_sv.sv` | Input file |

## 5. Pipe Operator

The pipe operator `|` passes the output of one command as input to another command.

```bash
cat -n rtl/apb_uart_sv.sv | sed -n '1,100p'
```

- `cat -n` adds line numbers.
- `|` passes the output to the next command.
- `sed -n '1,100p'` displays the first 100 lines.

## 6. Hidden Characters

```bash
cat -A Makefile
```

| Symbol | Meaning |
|--------|---------|
| `^I` | TAB character |
| `$` | End of line |
| `^M` | Carriage return |

## 7. Exit Status

```bash
echo $?
```

| Exit Status | Meaning |
|-------------|---------|
| `0` | Successful execution |
| Non-zero | Failure or command-specific status |
