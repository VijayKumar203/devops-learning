# Shell Scripting

## Scripting Language

Shell scripting is used to automate tasks by executing a sequence of Linux commands.

### Concepts

- Variables
- Data types
- Conditions
- Functions
- Loops
- Error handling

## Why Scripting?

Automation goals:

1. **Speed** – Execute tasks faster.
2. **Accuracy** – Reduce human errors.
3. **Consistency** – Execute the same steps consistently.
4. **Scalability** – Automate tasks across multiple servers.
5. **Documentation** – Maintain logs and history of what happened.
6. **Reusability** – Write once and reuse the script whenever required.

## Where to Store Scripts?

1. **Security** – Keep scripts and sensitive information secure.
2. **Sharing** – Share scripts with team members when required.
3. **Version Control** – Track changes and maintain different versions of scripts.

## Repositories / Version Control System

Version Control Systems (VCS) help track changes in source code and allow teams to collaborate.

### Centralized vs Decentralized / Distributed

**Centralized Version Control:**

- A central server stores the repository.
- Developers access the central server to work with the code.
- If the central server fails, it can affect the entire team.

**Distributed Version Control:**

- Every developer has a local copy of the repository and its history.
- Work can be performed locally.
- Changes can be shared with a remote repository.

**SVN** – Subversion, a centralized version control system.

**Git** – A distributed version control system created by Linus Torvalds.

**Git hosting platforms:**

- GitHub – Hosts source code and supports collaboration on open-source and private projects.
- Bitbucket
- GitLab

`git clone <repo-url>` – Downloads a repository to your laptop.

### Normal Folder vs Git Repository

- Normal folder – Contains files and directories.
- Git repository – Contains project files along with a hidden `.git` directory that stores version control information.

### Branching

Branching allows developers to create a separate line of development, make changes, test them, and request approval from team members. Once the changes are reviewed and approved, they can be merged into the main branch.

### IDE Tools

IDE stands for **Integrated Development Environment**.

Examples:

- Eclipse
- IntelliJ
- VS Code
- Sublime Text
- Notepad++
- TextPad

### Git Workflow

`VS Code / Workspace → Staging Area → Local Repository → Remote Repository`

**What is a staging area?**

It is a temporary area where we select the required files for the next commit. We can still remove staged changes before committing them.

`git add <file-name>` – Adds a file to the staging area.

**What is a local commit?**

A commit saves the staged changes in the local repository on your laptop. Git records information such as who made the commit, when it was made, and the commit message.

`git commit -m "first commit, hello world started"` – Saves staged changes in the local repository.

`git log` – Displays commit history.

**Push to Central / Remote Repository**

`git push origin main` – Pushes local commits to the remote repository.

Other developers can use `git pull` to download and integrate the latest changes from the remote repository into their local branch.

### Git Clone vs Git Pull

- `git clone` – Used the first time to download a repository.
- `git pull` – Used to get and integrate the latest changes from a remote repository.

![Git Workflow](/diagrams/git.png)
---

### Basic Git Commands

```bash
# Clone the repository
git clone <repo-url>

# Add files to staging area
git add .

# Commit changes to local repository
git commit -m "first commit"

# Configure Git username
git config --global user.name "Your Name"

# Configure Git email
git config --global user.email "your-email@example.com"

# View commit history
git log

# Push changes to remote repository
git push origin main
```

**Complete workflow:**

```bash
git add .
git commit -m "some message"
git push origin main
```

**Note:** Don't directly edit or perform development work inside production servers. Make changes in the development environment and deploy them through the required process.

## Shell Scripting Basics

`#!/bin/bash` – Shebang.

- It should be the first line of a Bash script.
- It tells the operating system which interpreter should execute the script.
- Bash checks the script syntax and executes its commands.

Examples of shells:

- K Shell
- C Shell
- Z Shell
- Bash Shell

`bash` – Bourne Again Shell.

`.sh` – Common file extension used for shell scripts.

`sh` and `bash` are different shell interpreters, even though some commands are compatible. Use `bash script.sh` to explicitly execute a Bash script.

![Shell Process](/diagrams/shell-process.png)
---

## Variables

A variable is a container that holds a value.

**Why use variables?**

1. DRY – Don't Repeat Yourself.
2. Reusability.
3. Flexibility – Change a value in one place instead of editing it everywhere.
4. Readability.
5. Maintainability – Makes scripts easier to update.

**Variable syntax:**

```bash
VAR_NAME=VALUE
```

Access a variable:

```bash
$VAR_NAME
${VAR_NAME}
```

Example:

```bash
COURSE="DevSecOps with AWS"
echo "$COURSE"
```

**Important:** Do not put spaces around `=` when assigning a variable.

### Passing Arguments to a Script

```bash
sh 04-variables.sh Trump Putin
```

Inside the script:

```bash
$1 = Trump
$2 = Putin
```

- `$1` – First argument.
- `$2` – Second argument.

### Environment Variables

Environment variables are variables exported to a process and made available to its child processes.

```bash
export COURSE="DevSecOps with AWS"
```

The variable is available to the current shell and its child processes.

**Make an Environment Variable Persistent**

Open the `.bashrc` file:

```bash
vim ~/.bashrc
```

Add:

```bash
export COURSE="DevSecOps with AWS"
```

Apply the changes:

```bash
source ~/.bashrc
```

`source ~/.bashrc` – Applies the changes to the current shell without requiring a new login.

### Execute a Command Inside a Script

`$(command)` – Executes a command and captures its output.

```bash
VAR_NAME=$(command)
```

Example:

```bash
CURRENT_DATE=$(date)
echo "$CURRENT_DATE"
```

**Calculate Script Execution Time**

```bash
START_TIME=$(date +%s)

# Script commands

END_TIME=$(date +%s)
EXECUTION_TIME=$((END_TIME - START_TIME))

echo "Script execution time: $EXECUTION_TIME seconds"
```

### Five Ways to Get Values in a Script

1. Declare and assign values inside the script.
2. Pass values from outside as arguments.
3. Read values using the `read` command.
4. Use environment variables.
5. Dynamically execute commands and capture their output.

### Special Variables

```bash
echo "All variables passed to the script: $@"
echo "All variables passed to the script: $*"
echo "Script name: $0"
echo "Current directory: $PWD"
echo "Who is running this: $USER"
echo "Home directory of user: $HOME"
echo "PID of this script: $$"

sleep 50 &
echo "PID of the last background command: $!"

echo "Previous command exit status: $?"
```

- `$@` – All arguments passed to the script, treated as separate arguments when quoted as `"$@"`.
- `$*` – All arguments passed to the script.
- `$0` – Script name.
- `$PWD` – Current working directory.
- `$USER` – Current username.
- `$HOME` – Home directory of the current user.
- `$$` – Process ID of the current shell script.
- `$!` – Process ID of the last background command.
- `$?` – Exit status of the previous command.

## Data Types

Examples of values:

- `vijaykumar` – Name / string.
- `12.22` – Decimal number.
- `12` – Integer.
- `3+4i` – Complex number.
- `log34` – Logarithmic expression.

Common programming language data types:

- Integer – Whole numbers.
- String – Text, such as `devops aws shell`.
- Boolean – `true` or `false`.
- Character – A single character, such as `a`, `b`, or `c`.
- Float – Decimal number, such as `33.34`.
- Decimal – Example: `33.836419859`.
- Long – Example: `9873471328`.

Examples from other programming languages:

```c
int i = 0, j = 0;
```

**Shell Script Data Types**

There are no explicit variable data types in ordinary Bash variable assignments. Values are generally stored and treated as strings. Arithmetic operations interpret values numerically when required.

```bash
VAR_NAME=VALUE
```

**Arrays**

An array is a collection of values. Array indexing starts from `0`.

```bash
Name=("Linux" "Shell" "Docker")

echo "${Name[0]}"  # Linux
echo "${Name[1]}"  # Shell
echo "${Name[2]}"  # Docker
```

Another example:

```bash
fruits=("Apple" "Banana")
```

### Ariane 5 Rocket Disaster

The Ariane 5 rocket was destroyed shortly after launch because of a software error involving the conversion of a floating-point value into a smaller integer type.

The software attempted to convert a 64-bit floating-point value representing horizontal velocity into a 16-bit signed integer. The value could not be represented in that smaller type, resulting in an overflow-related failure.

**Learning:** Data types, number ranges, and conversions must be handled carefully in software.

## Basic Operators in Shell Scripting

### Comparison Operators

Used to compare integer values.

| Operator | Meaning                  |
| -------- | ------------------------ |
| `-eq`    | Equal to                 |
| `-ne`    | Not equal to             |
| `-lt`    | Less than                |
| `-le`    | Less than or equal to    |
| `-gt`    | Greater than             |
| `-ge`    | Greater than or equal to |

### String Comparison Operators

| Operator | Meaning                                  |
| -------- | ---------------------------------------- |
| `=`      | Equal to                                 |
| `!=`     | Not equal to                             |
| `<`      | Less than in ASCII alphabetical order    |
| `>`      | Greater than in ASCII alphabetical order |

For `<` and `>` inside Bash `[[ ... ]]`, use:

```bash
[[ "$A" < "$B" ]]
[[ "$A" > "$B" ]]
```

### Arithmetic Operators

| Operator | Meaning                         |
| -------- | ------------------------------- |
| `+`      | Addition                        |
| `-`      | Subtraction                     |
| `*`      | Multiplication                  |
| `/`      | Division                        |
| `%`      | Modulus (remainder of division) |

For exponentiation or decimal calculations, external tools such as `bc` or `awk` can be used.

### Logical Operators

| Operator | Meaning     |    |            |
| -------- | ----------- | -- | ---------- |
| `&&`     | Logical AND |    |            |
| \`       |             | \` | Logical OR |
| `!`      | Logical NOT |    |            |

### File Test Operators

| Operator | Meaning                                       |
| -------- | --------------------------------------------- |
| `-e`     | Checks whether a file or path exists          |
| `-d`     | Checks whether a directory exists             |
| `-f`     | Checks whether a regular file exists          |
| `-s`     | Checks whether a file exists and is not empty |

## Conditions

Conditions are used to execute commands based on whether a condition is true or false.

### If Condition

```bash
if [ condition ]; then
    # Commands to execute if condition is true
fi
```

### If-Else Condition

```bash
if [ condition ]; then
    # Commands to execute if condition is true
else
    # Commands to execute if condition is false
fi
```

### If-Elif-Else Condition

```bash
if [ condition ]; then
    # Commands to execute if condition is true
elif [ another_condition ]; then
    # Commands to execute if the elif condition is true
else
    # Commands to execute if all conditions are false
fi
```

### Prime Number Check

A prime number is a number greater than `1` that is divisible only by `1` and itself.

```bash
#!/bin/bash

read -p "Enter a number: " NUM

if [ "$NUM" -le 1 ]; then
    echo "$NUM is not a prime number"
    exit 0
fi

IS_PRIME=1

for ((i=2; i*i<=NUM; i++))
do
    if [ $((NUM % i)) -eq 0 ]; then
        IS_PRIME=0
        break
    fi
done

if [ "$IS_PRIME" -eq 1 ]; then
    echo "$NUM is a prime number"
else
    echo "$NUM is not a prime number"
fi
```

## Exit Status

`$?` – Stores the exit status of the previous command.

- `0` – Success.
- Non-zero – Failure or another status.

Commonly, exit codes `1` to `127` indicate failure or other command-specific conditions. A command may use different non-zero values for different errors.

### Check Root Access

`id -u` – Displays the user ID of the current user.

- `0` – Root user.
- Any other value – Non-root user.

```bash
#!/bin/bash

if [ "$(id -u)" -eq 0 ]; then
    echo "You are running as root. Proceeding..."
else
    echo "Please run this script with root access."
    exit 1
fi
```

### Check Package Installation Status

Example: Install MySQL and check the exit status.

```bash
dnf install mysql -y

if [ $? -eq 0 ]; then
    echo "MySQL installation successful"
else
    echo "MySQL installation failed"
    exit 1
fi
```

### Install Multiple Packages

Install MySQL, Nginx, and Python3.

```bash
#!/bin/bash

dnf install mysql nginx python3 -y

if [ $? -eq 0 ]; then
    echo "Packages installed successfully"
else
    echo "Package installation failed"
    exit 1
fi
```

## Scripting / Programming Best Practices

1. Keep the code concise and avoid unnecessary commands.
2. Focus on readability.
3. Follow DRY – Don't Repeat Yourself.
4. Reuse functions wherever possible.
5. Write maintainable code.

## Functions

A function is a reusable block of code that performs a specific task. It can accept inputs and produce output.

**Function syntax:**

```bash
func_name() {
    # Commands
}
```

**Calling a function:**

```bash
func_name
```

**Passing inputs to a function:**

```bash
func_name arg1 arg2
```

Example:

```bash
#!/bin/bash

greet() {
    echo "Hello, $1"
}

greet "DevOps"
```

Output:

```text
Hello, DevOps
```

## Standard Color and Style Reference in Shell Scripting

```bash
RED="\e[31m"
GREEN="\e[32m"
YELLOW="\e[33m"
BLUE_BG="\e[44m"
```

These variables define ANSI escape sequences for terminal colors.

## Logs

Logs help record script execution details and troubleshoot issues.

### Create a Log Directory

```bash
mkdir -p "$LOGS_FOLDER"
```

`mkdir -p` – Creates parent directories if they don't exist and does not throw an error if the directory already exists.

### Write Script Execution Details to a Log File

```bash
echo "Script started executed at: $(date)" | tee -a "$LOG_FILE"
```

- `tee` – Displays output on the terminal and writes it to a file.
- Without `-a` – Overwrites the existing file.
- With `-a` – Appends output to the existing file.

### Log Package Installation Details

```bash
dnf list installed mysql &>> "$LOG_FILE_NAME"
```

## Redirections

Redirection is used to send command output to files or other destinations.

| Symbol | Meaning                                                           |
| ------ | ----------------------------------------------------------------- |
| `>`    | Redirects standard output; overwrites the file                    |
| `>>`   | Redirects standard output; appends to the file                    |
| `2>`   | Redirects standard error; overwrites the file                     |
| `2>>`  | Redirects standard error; appends to the file                     |
| `&>`   | Redirects standard output and standard error; overwrites the file |
| `&>>`  | Redirects standard output and standard error; appends to the file |

### Standard File Descriptors

| Number | Meaning                       |
| ------ | ----------------------------- |
| `0`    | Standard Input (stdin)        |
| `1`    | Standard Output (stdout)      |
| `2`    | Standard Error (stderr)       |
| `&`    | Used in combined redirections |

## Loops / Iteration

Loops are used to execute a set of commands repeatedly.

### Why Use Loops?

1. Reduce code duplication.
2. Avoid repeated manual effort.
3. Make scripts easier to maintain.
4. Handle dynamic workloads.
5. Execute repetitive tasks automatically.

Loops do not automatically improve performance; their main benefit is automating repeated operations.

### For Loop

```bash
for i in {1..20}
do
    echo "$i"
done
```

This loop prints numbers from `1` to `20`.

## Error Handling

Error handling determines what the script should do when a command fails.

**Important points:**

1. Can we move on after the error?
2. Expected errors should be handled.
3. Unexpected errors should not be silently ignored.
4. Decide whether the script should continue or stop based on the error.

A script should handle expected failures properly and stop when an unexpected failure makes it unsafe to continue.


## AWS CLI Basics

AWS CLI (Amazon Web Services Command Line Interface) is an open-source tool that allows users to interact with AWS services through a terminal or command prompt.

Using AWS CLI, we can manage AWS resources without logging into the AWS Management Console.

![AWS CLI](/diagrams/aws-cli.png)
---

#### Benefits of AWS CLI

- Manage AWS services from the command line.
- Automate repetitive tasks using scripts.
- Create, update, and delete AWS resources.
- Access AWS services from Linux, Windows, and macOS.
- Integrate AWS operations into CI/CD pipelines.
