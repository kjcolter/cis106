# Practice Test Cheat Sheet & Command Reference

A quick-reference guide covering the rules, commands, and explanations for each section of `test_instructions.md`.

---

## Pre-Work & Submission

### Rules to Remember
* **Only VirtualBox** should be running on the host OS.
* Keep **VS Code** and **Firefox** closed unless a question specifically instructs you to open them.
* **Do not push** anything to GitHub. `git clone` is the only git command you need.
* Take a screenshot of the terminal showing the commands used for creating the directory and Markdown file, and save it inside `~/practice-final`.

### Commands
```bash
mkdir -p ~/practice-final
cd ~/practice-final
touch first-name_last-name-practice-test.md
git clone https://codeberg.org/doable99/practice_test_files.git
```

* **`mkdir -p ~/practice-final`** — Creates the `practice-final` directory in your home folder (`~`). The `-p` flag prevents an error if the directory already exists and creates any missing parent folders.
* **`cd ~/practice-final`** — Changes your current working directory into `~/practice-final`.
* **`touch first-name_last-name-practice-test.md`** — Creates a new empty Markdown file inside the directory. (Replace `first-name_last-name` with your actual name.)
* **`git clone <url>`** — Downloads a complete copy of the remote repository containing the practice test files to your machine.

### Final Packaging
```bash
cd ~
zip -r practice-final.zip practice-final
```
* **`zip -r practice-final.zip practice-final`** — Compresses the entire `practice-final` folder and everything inside it (`-r` means recursive) into a `.zip` archive for submission. *(Remember to also convert your `.md` file to PDF.)*

---

## Question 1 — Fix Broken Website (Lab 9)

### Goal
Download and extract `broken.zip`, inspect `index.html`, `styles.css`, and `script.js` to see where asset paths expect files to live, create the needed folders, and move the files without modifying the code.

### Commands
```bash
wget https://cis106.com/assets/lab8/broken.zip
unzip broken.zip
cat index.html
grep -E "href=|src=" index.html
cat styles.css
cat script.js
mkdir -p <required_directories>
mv <file> <destination_directory>/
```

* **`wget <url>`** — Downloads the file from the specified URL directly to your current directory.
* **`unzip broken.zip`** — Extracts the contents of the `.zip` archive.
* **`cat <file>`** — Prints the full contents of a file to the terminal so you can inspect it.
* **`grep -E "href=|src=" index.html`** — Searches `index.html` for lines containing `href=` or `src=` (`-E` enables extended regular expressions so `|` means "or"), quickly revealing expected folder paths for CSS, JS, and images.
* **`mkdir -p <dirs>`** — Creates the directory structure referenced by the HTML/CSS/JS files.
* **`mv <file> <dest>/`** — Moves each file into its matching folder.

**Screenshots required:** All commands used + Firefox displaying the fixed `index.html`.

---

## Question 2 — Analyze `access.log` (Lab 8)

### Rules
* **Allowed commands:** `cat`, `tac`, `head`, `tail`, `cut`, `sort`, `wc`
* **Forbidden:** `>`, `grep`, `awk`

### Commands
```bash
bash cha18.sh
wc -l access.log
head -n 1 access.log | cut -d ' ' -f 3
tail -n 1 access.log | cut -d ' ' -f 3
head -n 15 -v access.log
tail -n 15 -v access.log
cut -d ' ' -f 3 access.log
sort -k 3 -o sorted_access_log_by_uname.log access.log
sort -k 4 -o sorted_access_log_by_endpoint.log access.log
```

* **`bash cha18.sh`** — Runs the setup script to generate/fetch `access.log`.
* **`wc -l access.log`** — Counts the total number of lines (`-l`) in the log file, representing the total number of logged events.
* **`head -n 1 access.log`** — Prints only the very first line (`-n 1`) of the file.
* **`tail -n 1 access.log`** — Prints only the very last line (`-n 1`) of the file.
* **`|`** — A pipe; sends the output of the command on the left as input to the command on the right.
* **`cut -d ' ' -f 3`** — Splits each line using a space as the delimiter (`-d ' '`) and extracts field 3 (`-f 3`), which is the username.
* **`head -n 15 -v access.log`** — Shows the first 15 lines (`-n 15`) and includes a header with the filename (`-v` for verbose).
* **`tail -n 15 -v access.log`** — Shows the last 15 lines (`-n 15`) and includes a header with the filename (`-v`).
* **`sort -k 3 -o sorted_access_log_by_uname.log access.log`** — Sorts lines alphabetically by column 3 (username, `-k 3`) and writes the output directly to the specified file (`-o`) without using the forbidden `>` operator.
* **`sort -k 4 -o sorted_access_log_by_endpoint.log access.log`** — Sorts lines alphabetically by column 4 (endpoint, `-k 4`) and saves directly to the specified file (`-o`).

**Formatted output (`<user> accessed: <endpoint>`):**
```bash
cut -d ' ' -f 3,4 access.log | tr ' ' ':' | sed 's/:/ accessed: /'
```
* **`cut -d ' ' -f 3,4`** — Extracts both field 3 (username) and field 4 (endpoint).
* **`tr ' ' ':'`** — Translates the space between the username and endpoint into a colon.
* **`sed 's/:/ accessed: /'`** — Replaces the colon with ` accessed: `. *(Verify against your semester's permitted command list before using `tr`/`sed`.)*

---

## Question 3 — Brace Expansion & Wildcards (Lab 7)

### Rules
* Terminal only (no file manager).
* Must use **brace expansion** for `mkdir` (do not create directories one by one).
* Must use **wildcards** for every `mv` command (do not move files individually).

### Commands
```bash
curl https://cis106.com/assets/scripts/chq-lab7.sh | bash
cp -r ~/website_ch1_lab7 ~/website_ch1_lab7_backup
cd ~/website_ch1_lab7
mkdir -p app assets/{css,images} components config/deploy data pages
mv *.js app/
mv *.css assets/css/
mv *.{svg,jpg,png,raw} assets/images/
mv {footer,header,navbar,sidebar}.html components/
mv *.conf* config/
mv *.sh config/deploy/
mv *.[jJ][sS][oO][nN] data/
mv post*.html pages/
tree
```

* **`curl <url> | bash`** — Downloads the setup script from the URL and pipes it directly into `bash` to run it.
* **`cp -r <src> <dest>`** — Makes a recursive (`-r`) backup copy of the directory before you reorganize it.
* **`mkdir -p app assets/{css,images} components config/deploy data pages`** — Uses brace expansion (`{css,images}`) to create `assets/css` and `assets/images` along with all other required folders in a single command.
* **`mv *.js app/`** — Wildcard `*` matches any characters before `.js`, moving all JavaScript files into `app/`.
* **`mv *.css assets/css/`** — Moves all CSS files into `assets/css/`.
* **`mv *.{svg,jpg,png,raw} assets/images/`** — Combines `*` wildcard with brace expansion to move all image formats in one command.
* **`mv {footer,header,navbar,sidebar}.html components/`** — Uses brace expansion to move the four layout component HTML files at once.
* **`mv *.conf* config/`** — Matches `.conf`, `.conf.bk`, and `.conf.old` files and moves them into `config/`.
* **`mv *.sh config/deploy/`** — Moves all shell script files into `config/deploy/`.
* **`mv *.[jJ][sS][oO][nN] data/`** — Uses character-class wildcards to match `.json`, `.Json`, and `.JSON` regardless of capitalization.
* **`mv post*.html pages/`** — Moves `post1.html`, `post2.html`, and `post3.html` into `pages/`.
* **`tree`** — Displays a visual directory tree so you can verify it matches `10 directories, 29 files` with `404.html`, `index.html`, and `Robots.txt` at the root.

---

## Question 4 — Slideshow Images (Lab 6)

### Goal
Download 3 horizontal `.jpg` images from Pexels.com, and rename + move each file in **1 command per file** (3 commands total).

### Commands
```bash
mv ~/Downloads/old_name1.jpg /path/to/slideshow/img1.jpg
mv ~/Downloads/old_name2.jpg /path/to/slideshow/img2.jpg
mv ~/Downloads/old_name3.jpg /path/to/slideshow/img3.jpg
```

* **`mv <old_path> <new_path>`** — Moves a file to a new directory and renames it simultaneously in a single command.

**Screenshots required:** The 3 `mv` commands + 3 screenshots of Firefox showing `index.html` (or a `gifcap` GIF navigating Next/Previous).

---

## Question 5 — Marsten House Hidden Keys (Lab 5)

### Rules
* Allowed commands: `ls`, `pwd`, `cd`, `tree`, `realpath`
* Navigate with **`cd` using relative paths only**.
* Reveal key locations with **`realpath` using absolute paths only**.

### Commands
```bash
pwd
ls
cd <subdirectory>
cd ..
tree
realpath /absolute/path/to/key1
```

* **`pwd`** — Prints the current working directory (shows where you currently are).
* **`ls`** — Lists the files and subdirectories inside your current location.
* **`cd <subdirectory>`** — Moves into a child directory using a relative path.
* **`cd ..`** — Moves up one directory level (back to the parent room).
* **`tree`** — Displays the full map of Marsten House (screenshot this!).
* **`realpath /full/path/to/key`** — Resolves and displays the canonical absolute path to a hidden key.

---

## Question 6 — System Admin Info & Script

### Individual Commands
```bash
free -h
uname -s -r -v -o
uptime -p
who | wc -l
hostname
hostname -I
```

* **`free -h`** — Displays total, used, and free memory (RAM and swap) in human-readable units (`-h`, e.g., MB/GB).
* **`uname -s -r -v -o`** — Displays kernel name (`-s`), kernel release (`-r`), kernel version (`-v`), and operating system (`-o`).
* **`uptime -p`** — Shows how long the system has been running in a clean, human-readable format (`-p` for pretty).
* **`who | wc -l`** — Lists currently logged-in users (`who`) and counts the lines (`wc -l`) to get the total. *(For total system user accounts in the OS, use `wc -l /etc/passwd`.)*
* **`hostname`** — Displays the machine's hostname.
* **`hostname -I`** — Displays the machine's IP address(es).

### Clean Script Template (`sysinfo.sh`)
```bash
#!/bin/bash
echo "=== System Information ==="
echo "Memory:"
free -h
echo "Kernel / OS: $(uname -s -r -v -o)"
echo "Uptime: $(uptime -p)"
echo "Logged-in users: $(who | wc -l)"
echo "Hostname: $(hostname)"
echo "IP Address: $(hostname -I)"
```

### Make Executable & Run
```bash
chmod +x sysinfo.sh
./sysinfo.sh
```
* **`chmod +x sysinfo.sh`** — Adds execute (`+x`) permission so the script can be run as a program.
* **`./sysinfo.sh`** — Executes the script from the current directory.

**Screenshots required:** Each individual command + script source code + script output.

---

## Question 7 — Markdown Resume

Create a `.md` file using Leo's information that includes all required Markdown elements:

* **Headings:** `# Name`, `## Experience`, `### Job Title`
* **Bold & italic text:** `**bold text**` and `*italic text*`
* **Table:**
  ```markdown
  | Skill | Level |
  | :--- | :--- |
  | Linux | Intermediate |
  ```
* **Image:** `![Alt text](path/to/image.jpg)`

---

## Question 8 — Organize Web Server Files

### Commands
```bash
git clone <repository-url>
cat index.html
mkdir -p assets/{css,js,images}
mv *.css assets/css/
tree
```

* **`git clone <repository-url>`** — Downloads the repository provided by your instructor.
* **`cat index.html`** — Inspects the HTML markup to identify the directory structure required for assets.
* **`mkdir -p <brace-expansion>`** — Creates all necessary directories using brace expansion (required for credit).
* **`mv <wildcard> <destination>/`** — Moves files into their respective folders using wildcards (required for credit).
* **`tree`** — Verifies the final directory layout (you can also use `ls -R` for a recursive listing).

**Final step:** Open `index.html` in Firefox to verify it displays properly, take screenshots of all commands and the fixed website, then **close Firefox**.