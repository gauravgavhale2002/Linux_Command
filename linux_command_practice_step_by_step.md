# 🐧 Linux Commands Practice (Git Bash / Linux Server)

> **Author:** Gaurav Gavhale  \
> **Environment:** Git Bash (MINGW64) / Linux Server  \
> **Purpose:** Beginner-to-Server level Linux command practice

---

## 🔰 Prerequisites
- Windows system
- **Git Bash installed**
- Basic terminal knowledge

> ℹ️ All commands below work **exactly the same** on a real Linux server (except `chown` in Git Bash).

---

## 🟢 Step 1: Open Git Bash
Navigate to your workspace and open Git Bash.

Prompt should look like:
```bash
Gaurav.Gavhale@CREO-LT117 MINGW64 /d/GenAI/Linux Command
$
```

---

## 🟢 Step 2: Create Practice Folder
```bash
mkdir linux_practice
cd linux_practice
```

Check location:
```bash
pwd
ls
```

---

## 🟢 Step 3: Create a File
```bash
touch file.txt
ls
```

---

## 🟢 Step 4: Write Content Using Nano Editor
```bash
nano file.txt
```

Write the following:
```
My name is Gaurav
This is Linux practice using Git Bash
```

<span style="color:green"><b>Save & Exit</b></span>  \
- Save: `CTRL + O` → Enter  \
- Exit: `CTRL + X`

Verify content:
```bash
cat file.txt
```

---

## 🔐 Step 5: Check File Permissions
```bash
ls -l file.txt
```

Example output:
```
-rw-r--r-- 1 user user file.txt
```

---

## 🔐 Step 6: Change Permissions (chmod)

### ✅ Normal text file permission
```bash
chmod 644 file.txt
```

### 🔴 Make file read-only (practice)
```bash
chmod 444 file.txt
```

> ⚠️ After this, nano save will fail with **Permission denied**

### 🟢 Fix permission (restore write access)
```bash
chmod u+w file.txt
```

Check again:
```bash
ls -l file.txt
```

---

## 👤 Step 7: Ownership Change (chown)

> ⚠️ **Git Bash Limitation:** `chown` does not fully work on Windows.

### ✅ Real Linux Server Command:
```bash
chown gaurav:dev file.txt
```

Recursive (folder):
```bash
chown -R gaurav:dev linux_practice
```

---

## 🔍 Step 8: Find Commands

### 🔎 Find file by name
```bash
find . -name file.txt
```

### 🔎 Find by permission
```bash
find . -name file.txt -perm 644
```

### 🔎 Recently modified (last 1 day)
```bash
find . -name file.txt -mtime -1
```

---

## 📦 Step 9: Copy & Backup

### 📄 Copy file
```bash
cp file.txt file_backup.txt
```

### 📁 Copy folder
```bash
cp -r linux_practice linux_practice_backup
```

### 🗜 Create backup archive
```bash
tar -cvf linux_practice.tar linux_practice
```

### 📤 Extract backup
```bash
mkdir restore
tar -xvf linux_practice.tar -C restore
```

---

## 🗑 Step 10: Delete (Be Careful)

### Delete file
```bash
rm file_backup.txt
```

### Delete folder
```bash
rm -r linux_practice_backup
```

> 🚨 **Warning:** `rm -rf` has no undo

---

## 🎯 Common Errors & Fixes

| Error | Reason | Fix |
|-----|------|-----|
| Permission denied | No write permission | `chmod u+w file.txt` |
| Command not found | Wrong terminal | Use Git Bash |
| Nano save fails | Read-only file | Change permission |

---

## 🧠 Real Server Tips
- `644` → Config / text files
- `600` → Secret files
- `755` → Scripts / folders
- Always check permissions before editing

---

## ✅ Conclusion
You have successfully practiced **real Linux commands** using Git Bash, equivalent to a production Linux server.

🚀 **Next Topics:**
- `grep` & pipes
- `vim` editor
- Server deployment permissions
- Linux interview questions

---

**Happy Learning!**

