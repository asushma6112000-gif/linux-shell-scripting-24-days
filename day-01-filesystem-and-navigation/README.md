# Day 1 – Linux Filesystem Hierarchy & File Navigation

## 1. Lab Environment

- **Cloud:** AWS EC2
- **Instance Name:** `linux-practicing`
- **Instance ID:** `i-000423cc0a6e2ec45`
- **Operating System:** Ubuntu 26.04.1 LTS
- **Kernel:** Linux 7.0.0-1021-aws
- **Architecture:** x86_64
- **Username:** `ubuntu`
- **Home Directory:** `/home/ubuntu`

---

## 2. What is Linux?

Linux is an open-source operating system kernel.

It manages:
- CPU
- Memory (RAM)
- Storage
- Processes
- Hardware
- Users and permissions

**DevOps Usage:** Linux is widely used to run cloud servers, applications, databases, Docker containers and Kubernetes workloads.

## 3. Basic Linux Commands

### Check Current User

```bash
whoami
```

Shows the currently logged-in username.

### Check Current Directory

```bash
pwd
```

Displays the present working directory.

Example:
```text
/home/ubuntu
```

### List Files and Directories

```bash
ls
```

Shows files and directories.

```bash
ls -l
```

Shows detailed information.

```bash
ls -a
```

Shows hidden files.

```bash
ls -la
```

Shows all files, including hidden files, with detailed information.

---

## 4. Linux Filesystem Hierarchy

Linux uses a single directory structure starting from `/`, called the root directory.

Important directories:

| Directory | Purpose |
|---|---|
| `/` | Root of the entire filesystem |
| `/root` | Root user's home directory |
| `/home` | Normal users' home directories |
| `/etc` | System and application configuration |
| `/var` | Variable data |
| `/var/log` | System and application logs |
| `/proc` | Virtual filesystem containing process and kernel information |
| `/tmp` | Temporary files |
| `/opt` | Optional third-party software |
| `/usr/bin` | Common executable commands |
| `/bin` | Essential user commands (often linked to `/usr/bin`) |
| `/boot` | Files needed for booting Linux |
| `/dev` | Device files |
| `/mnt` | Temporary mount points |
| `/media` | Removable media mount points |

### Important DevOps Directories

**`/etc`**
- Stores configuration files.
- Example: SSH and Nginx configuration.

**`/var/log`**
- Stores system and application logs.
- Useful for troubleshooting.

**`/proc`**
- Provides live kernel and process information.
- Example: CPU and memory details.

**`/home/ubuntu`**
- Home directory of the normal Ubuntu user.
- Used to store personal files and projects.

**`/root`**
- Home directory of the root administrator.

---

## 5. Inspect Linux Directories

### View Root Directory

```bash
ls -la /
```

### View Configuration Files

```bash
ls /etc | head -n 15
```

### View Log Files

```bash
ls -lh /var/log
```

### View CPU Information

```bash
head -n 10 /proc/cpuinfo
```

### View Memory Information

```bash
head -n 5 /proc/meminfo
```

**Important:**
- `/proc/cpuinfo` provides CPU information.
- `/proc/meminfo` provides memory information.
- `/proc` is a virtual filesystem, not a normal directory storing static files.

---

## 6. Create Linux Directories

### Create One Directory

```bash
mkdir day1
```

### Create Multiple Directories

```bash
mkdir configs logs scripts
```

### Create Nested Directories

```bash
mkdir -p ~/day1-lab/{configs,logs,scripts}
```

The `-p` option creates parent directories when needed.

The `{}` syntax creates multiple directories using one command.

### Change Directory

```bash
cd ~/day1-lab
```

### Return to Home Directory

```bash
cd ~
```

---

## 7. Create a File

```bash
echo "hello devops" > original.txt
```

Explanation:
- `echo` prints text.
- `>` redirects the output into a file.
- `original.txt` is the filename.

View the file:

```bash
cat original.txt
```

Output:

```text
hello devops
```

---

## 8. Linux Inode

An inode is a data structure used by Linux filesystems to store information about a file.

It contains information such as:
- File permissions
- File owner
- File size
- Timestamps
- Pointers to file data blocks
- Link count

An inode does not store the filename itself.

Check inode numbers:

```bash
ls -li
```

**Interview point:** Two filenames can point to the same inode when they are hard links to the same file.

---

## 9. Hard Link

A hard link is another filename pointing to the same inode and file data.

Create a hard link:

```bash
ln original.txt hardlink.txt
```

Check inode numbers:

```bash
ls -li original.txt hardlink.txt
```

Example output:

```text
290682 -rw-rw-r-- 2 ubuntu ubuntu 13 hardlink.txt
290682 -rw-rw-r-- 2 ubuntu ubuntu 13 original.txt
```

Both files have the same inode number.

### What happens when the original file is deleted?

```bash
rm original.txt
cat hardlink.txt
```

Output:

```text
hello devops
```

The data remains accessible through the hard link.

**Important points:**
- Same inode number.
- Same underlying file data.
- Link count increases.
- Normally cannot create hard links to directories.
- Cannot cross filesystem boundaries.

---

## 10. Soft Link (Symbolic Link)

A soft link is a separate file that points to another file's path.

Create a soft link:

```bash
ln -s original.txt symlink.txt
```

Check the link:

```bash
ls -li symlink.txt
```

Example:

```text
290683 lrwxrwxrwx 1 ubuntu ubuntu 12 symlink.txt -> original.txt
```

### Explanation

- `ln` creates a link.
- `-s` creates a symbolic link.
- `symlink.txt` is the link name.
- `original.txt` is the target.

### What happens when the original file is deleted?

```bash
rm original.txt
cat symlink.txt
```

Output:

```text
No such file or directory
```

The symbolic link becomes broken because its target no longer exists.

**Important points:**
- Has its own inode.
- Points to a target path.
- Can link to directories.
- Can cross filesystem boundaries.
- Can become broken when the target is deleted or moved.

---

## 11. Hard Link vs Soft Link

| Feature | Hard Link | Soft Link |
|---|---|---|
| Command | `ln` | `ln -s` |
| Inode | Same as original | Different inode |
| Data | Same underlying data | Points to target path |
| Original deleted | Data remains accessible | Link becomes broken |
| Directories | Normally not allowed | Allowed |
| Filesystem boundary | Cannot cross | Can cross |
| Link type | Another directory entry | Separate symbolic link |

### Easy way to remember

**Hard Link:** Two names, same inode.

**Soft Link:** A shortcut pointing to another path.

---

## 12. Linux File Permissions – Basic Understanding

Linux displays permissions using commands such as:

```bash
ls -l
```

Example:

```text
-rw-rw-r-- 2 ubuntu ubuntu 13 original.txt
```

Permission groups:

- `r` = Read
- `w` = Write
- `x` = Execute

Three permission groups:

- Owner
- Group
- Others

Detailed permission management will be covered in a later Linux lab.

---

## 13. Troubleshooting – Errors Faced During Day 1

| Error | Cause | Solution |
|---|---|---|
| `ls: cannot access 'symlink.txt'` | Used `ls -s` instead of `ln -s` | Run `ln -s original.txt symlink.txt` |
| `ls: cannot access 'hardlink'` | Forgot `.txt` extension | Use `hardlink.txt` |
| Soft link reports `No such file or directory` | Original target was deleted | Recreate the target file or link |

### Important Learning

Linux commands must be typed correctly.

Small mistakes in command names, filenames and options can cause errors.

Always verify filenames using:

```bash
ls -la
```

---

## 14. Day 1 Practical Commands – Quick Revision

```bash
# Check current user
whoami

# Check current directory
pwd

# List root directory
ls -la /

# Inspect configuration directory
ls /etc | head -n 15

# Inspect logs
ls -lh /var/log

# Inspect CPU
head -n 10 /proc/cpuinfo

# Inspect memory
head -n 5 /proc/meminfo

# Create lab directories
mkdir -p ~/day1-lab/{configs,logs,scripts}

# Enter lab directory
cd ~/day1-lab

# Create a file
echo "hello devops" > original.txt

# Create hard link
ln original.txt hardlink.txt

# Create soft link
ln -s original.txt symlink.txt

# Check inode numbers
ls -li original.txt hardlink.txt symlink.txt

# Delete original file
rm original.txt

# Test hard link
cat hardlink.txt

# Test soft link
cat symlink.txt

# Cleanup
cd ~
rm -rf ~/day1-lab
```

---

## 15. Day 1 Interview Questions and Answers

### Q1. What is Linux?

Linux is an open-source operating system kernel. It manages hardware resources such as CPU, memory and storage and allows applications to run.

### Q2. What is the root directory?

`/` is the top-level directory in Linux. All files and directories exist under it.

### Q3. What is the difference between `/root` and `/home`?

`/root` is the home directory of the root administrator. `/home` contains home directories of normal users.

### Q4. What is `/etc`?

It stores system and application configuration files.

### Q5. What is `/var/log`?

It stores system and application logs. We use logs to troubleshoot issues.

### Q6. What is `/proc`?

It is a virtual filesystem that provides live information about processes, CPU, memory and the kernel.

### Q7. What is an inode?

An inode stores file metadata and information needed to locate its data blocks. It does not store the filename.

### Q8. What is a hard link?

A hard link is another filename pointing to the same inode and underlying file data.

### Q9. What is a soft link?

A soft link is a separate file that points to another file or directory using its path.

### Q10. What happens if the original file is deleted?

The hard link continues to access the file data. The soft link becomes broken if its target is deleted.

### Q11. How do you check inode numbers?

```bash
ls -li
```

### Q12. How do you create a symbolic link?

```bash
ln -s original.txt symlink.txt
```

### Q13. What is the purpose of `mkdir -p`?

It creates directories and missing parent directories without reporting an error if the directory already exists.

### Q14. How do you check memory information in Linux?

```bash
head -n 5 /proc/meminfo
```

### Q15. How do you check CPU information?

```bash
head -n 10 /proc/cpuinfo
```

---

## 16. Real-Time DevOps Usage

As a Cloud & DevOps Engineer, you will use these directories regularly.

| Situation | Directory / Command |
|---|---|
| Check Nginx configuration | `/etc/nginx/` |
| Troubleshoot application logs | `/var/log/` |
| Check CPU details | `/proc/cpuinfo` |
| Check memory details | `/proc/meminfo` |
| Store scripts | `/home/ubuntu/scripts/` |
| Check file inode | `ls -li` |
| Create application directories | `mkdir -p` |

Example:

If an Nginx application is not working, you may inspect:

```bash
ls -la /etc/nginx/
ls -lh /var/log/nginx/
```

These commands help you locate configuration and log files before troubleshooting further.

---

## 17. Day 1 Completion Checklist

- [x] Understand what Linux is.
- [x] Identify the logged-in user.
- [x] Check the current directory.
- [x] Explore the Linux root filesystem.
- [x] Understand important Linux directories.
- [x] Inspect CPU and memory information.
- [x] Create directories and files.
- [x] Understand inode numbers.
- [x] Create hard links.
- [x] Create symbolic links.
- [x] Test link behavior after deleting the original.
- [x] Troubleshoot command errors.
- [x] Revise interview questions.

**Status: DAY 1 COMPLETED**

## 18. Day 2 Preview

**Topic: Linux File and Directory Management**

Upcoming commands:

- `touch`
- `cat`
- `less`
- `cp`
- `mv`
- `rm`
- `mkdir`
- `rmdir`
- `find`
- `locate`

Goal: Learn file management practically and explain the commands confidently in junior Cloud & DevOps interviews.

## Lab Verification Screenshot
![Day 1 Hard vs Soft Link Lab](./screenshots/day-01-hard-vs-soft-link.png)
