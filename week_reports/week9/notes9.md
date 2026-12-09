# Notes 9

## 1. grep

### Definition
The **grep** command is used to search for specific words or text inside a file. I can use it when I don't want to read through an entire file just to find one thing. Linux will show me the lines that contain the word I'm looking for.

### Usage / Formula

```bash
grep "word" filename
```

- **grep** – The command used to search.
- **"word"** – The text I want to find.
- **filename** – The file I want to search through.

### Examples

**Example 1:** Search for the word **Linux** in a file.

```bash
grep "Linux" CIS106_notes.txt
```

This displays every line in the file that contains the word Linux.

**Example 2:** Search without worrying about uppercase or lowercase letters.

```bash
grep -i "linux" CIS106_notes.txt
```

The **-i** option makes the search ignore capitalization. It can find Linux, linux, or LINUX.

**Example 3:** Show the line numbers where a word appears.

```bash
grep -n "assignment" CIS106_notes.txt
```

The **-n** option displays the line number next to each matching line.

---

## 2. awk

### Definition
The **awk** command is useful when working with information that is separated into columns. It lets me pick out certain pieces of information instead of displaying the entire line. For example, I can use it to show only a student's name or grade from a file.

### Usage / Formula

```bash
awk '{print $1}' filename
```

- **awk** – The command used to work with text and columns.
- **$1** – Represents the first column.
- **print** – Tells Linux what information to display.
- **filename** – The file I want to work with.

### Examples

**Example 1:** Display the first column in a file.

```bash
awk '{print $1}' students.txt
```

This displays only the information in the first column.

**Example 2:** Display the first and second columns.

```bash
awk '{print $1, $2}' students.txt
```

This displays the first two columns from each line.

**Example 3:** Display the second column from a grades file.

```bash
awk '{print $2}' grades.txt
```

This is helpful if I only want to see the grades without displaying the other information.

---

## 3. sed

### Definition
The **sed** command is used to make changes to text in a file or in command output. One thing I can use it for is replacing a word with another word. It is useful when I need to make a quick change without opening the file and editing everything myself.

### Usage / Formula

```bash
sed 's/old/new/' filename
```

- **sed** – The command used to edit or change text.
- **s** – Stands for substitute.
- **old** – The word I want to replace.
- **new** – The word I want to put in its place.
- **filename** – The file I want to use.

### Examples

**Example 1:** Replace the word **old** with **new** in the displayed output.

```bash
sed 's/old/new/' notes.txt
```

This replaces the first matching occurrence on each line in the output. It does not change the original file.

**Example 2:** Replace every occurrence of a word on each line.

```bash
sed 's/Linux/Ubuntu/g' notes.txt
```

The **g** tells sed to replace all matching occurrences on each line instead of just the first one.

**Example 3:** Display the file without lines containing a certain word.

```bash
sed '/delete/d' notes.txt
```

The **d** tells sed to delete matching lines from the output. It does not delete those lines from the original file.

---

## 4. Using the Pipe ( | )

### Definition
A **pipe ( | )** lets me take the output from one command and send it directly into another command. Instead of running commands separately, I can connect them together. The first command does its job, and the next command uses its output.

### Usage / Formula

```bash
command1 | command2
```

- **command1** – The first command that produces output.
- **|** – Sends the output to the next command.
- **command2** – The command that receives and works with that output.

### Examples

**Example 1:** Search through a list of files for a specific word.

```bash
cat CIS106_notes.txt | grep "Linux"
```

The **cat** command displays the file, and **grep** searches that output for the word Linux.

**Example 2:** Sort a list of names.

```bash
cat students.txt | sort
```

The **cat** command displays the names, and **sort** puts them in alphabetical order.

**Example 3:** Count how many lines contain a certain word.

```bash
cat assignments.txt | grep "Linux" | wc -l
```

This searches for lines containing Linux and then counts how many matching lines there are.

---

## 5. Saving Output to a File ( > )

### Definition
The **greater-than sign ( > )** is used to save the output of a command into a file. This is helpful when I want to keep the results instead of just seeing them in the terminal.