# Notes 6

## 1. `mkdir`

**Definition:**

The `mkdir` command is used to make new directories in Linux. It helps keep files organized by allowing you to create folders for different things.

**Usage/Formula:**

```bash
mkdir [directory_name]
```

**Examples:**

- Create a folder called PCCC:

```bash
mkdir PCCC
```

- Create multiple folders at once:

```bash
mkdir Math Science English
```

- Create folders inside other folders:

```bash
mkdir -p School/Classes/CIS106
```

## 2. `touch`

**Definition:**

The `touch` command is used to create a new empty file. It can also update the timestamp of a file that already exists.

**Usage/Formula:**

```bash
touch [file_name]
```

**Examples:**

- Create an empty file called notes.txt:

```bash
touch notes.txt
```

- Create multiple files at once:

```bash
touch file1.txt file2.txt file3.txt
```

- Update the timestamp of an existing file:

```bash
touch lab6.txt
```

## 3. `rm`

**Definition:**

The `rm` command is used to remove files and directories. It is useful when you want to delete something you no longer need. You should be careful with this command because deleted files are not always easy to get back.

**Usage/Formula:**

```bash
rm [options] [file_name]
```

**Examples:**

- Delete a file called notes.txt:

```bash
rm notes.txt
```

- Delete multiple files at once:

```bash
rm file1.txt file2.txt
```

- Delete a folder and everything inside it:

```bash
rm -r PCCC
```

## 4. `cp`

**Definition:**

The `cp` command is used to copy files or directories. It comes in handy when you want to make a backup or have the same file in more than one location.

**Usage/Formula:**

```bash
cp [options] [source] [destination]
```

**Examples:**

- Copy notes.txt and name the new copy backup.txt:

```bash
cp notes.txt backup.txt
```

- Copy a file into another folder:

```bash
cp homework.txt PCCC/
```

- Copy an entire folder and its contents:

```bash
cp -r PCCC PCCCBackup
```

## 5. `mv`

**Definition:**

The `mv` command is used to move files and directories from one place to another. It can also be used to rename files without creating another copy.

**Usage/Formula:**

```bash
mv [options] [source] [destination]
```

**Examples:**

- Rename a file from notes.txt to classnotes.txt:

```bash
mv notes.txt classnotes.txt
```

- Move a file into the School folder:

```bash
mv homework.txt PCCC/
```

- Move a file into another folder and give it a new name:

```bash
mv notes.txt PCCC/CIS106.txt
```
