# Mission 3: Understand the Operating System

## 1. Task / objective

Understand how an operating system manages computer hardware, running processes, storage, files, paths and permissions.

## 2. Work completed

### Task 3.1 — Explore Your Operating System

- Information explored 
Operating system
Current Account 
Available Storage 
System Activity 
- What it tells me 
Shows which OS is running 
Shows which account is active 
Shows available and used disk space
Shows running applications and process
- My observation
I am using macOS
Checked my active account 
Checked storage using Terminal
Observed running system Activity



### Task 3.2 — Understand Processes

- A process is a program that is currently running on a computer.
- PID stands for Process ID.
- Every running process has a unique process identifier.
- The PID helps the operating system identify and manage processes.
- Examples of processes:
  - Google Chrome
  - VS Code

### Task 3.3 — Understand Paths and Permissions

**Difference between absolute and relative paths:**

- An absolute path gives the complete location of a file or folder.
- A relative path gives the location based on the current working directory.

**File permissions:**

| Permission | Meaning | Example |
|---|---|---|
| r — Read | Allows reading a file. | Opening a text file. |
| w — Write | Allows modifying a file. | Editing a document. |
| x — Execute | Allows running a program. | Running a Python script. |

## Task 3.3 — Understand paths and permissions

### Commands Used
```bash
pwd
cd terminal-practice
pwd
ls -l notes.txt
```

### Paths Explanation & Examples
* **Difference between an absolute path and a relative path:**
  An **absolute path** specifies the complete location of a file or directory starting from the root directory (`/`), making it valid from anywhere on the system. A **relative path** specifies the location relative to your current working directory.
* **Examples from my assignment folder:**
  * **Absolute path:** `/Users/[redacted]/assignment-repo/terminal-practice`
  * **Relative path:** `./terminal-practice` (or `terminal-practice/notes.txt` from the main assignment folder)

### File Permissions Observation
* Running `ls -l notes.txt` showed the permission string `-rw-r--r--`.
* The first character (`-`) indicates a regular file, and the next three characters (`rw-`) represent the **owner's permissions**:
  * **Read (`r`):** Yes — the owner can view and read the file's contents.
  * **Write (`w`):** Yes — the owner can edit and modify the file.
  * **Execute (`x`):** No (`-`) — the owner cannot run this text file as a program.

---

## Task 3.4 — Explain operating-system responsibilities

| OS responsibility | Your explanation | Example |
| :--- | :--- | :--- |
| **Process management** | Starts, schedules, pauses, and stops running programs so multiple tasks share the CPU efficiently. | Running a web browser, text editor, and terminal simultaneously without crashing. |
| **Memory management** | Allocates RAM to active programs and frees it when closed so programs do not interfere with each other's data. | Assigning memory to open browser tabs and releasing it when tabs are closed. |
| **Device management** | Communicates with and controls hardware devices using software drivers. | Sending typed characters from the keyboard to the screen or audio to headphones. |
| **File management** | Organizes data into files and folders on storage drives and tracks file locations and metadata. | Creating, saving, and organizing `notes.txt` inside the `terminal-practice` directory. |
| **User interface / shell** | Provides a visual or command-line interface so users can interact with the computer. | Navigating folders in Finder/Explorer (GUI) or running `ls` and `cd` in Terminal (CLI). |
| **Security and permissions** | Protects system resources and files by authenticating users and enforcing read, write, and execute rules. | Requiring a password for system changes or restricting file edits (`-rw-r--r--`) to the owner. |

---

## 3. Commands / tools used
* `uname -a` : Displays operating system kernel and architecture information.
* `whoami` : Prints the currently logged-in account username.
* `df -h` : Shows disk usage and available space in human-readable units.
* `ps aux | head -n 15` : Lists running processes along with their PIDs and resource usage.
* `pwd` & `cd` : Verified absolute and relative directory paths.
* `ls -l` : Inspected file permission strings (`-rw-r--r--`).
* `git add`, `git commit`, `git push` : Committed and pushed Mission 3 documentation.

## 4. My understanding
* The operating system manages hardware resources (CPU, RAM, disk, devices) so applications can run safely without interfering with one another.
* Every running app or background service is tracked as a separate process with its own unique PID.
* File paths and `rwx` permission bits protect system integrity and control who can view, edit, or execute files.
