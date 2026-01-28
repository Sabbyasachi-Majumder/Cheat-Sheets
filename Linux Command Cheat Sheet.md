### **Remote Access and User Management**

- **ssh**: Used to **connect to a remote Linux machine** by specifying a user and the server IP.
  - _Example_: `ssh user@192.168.1.1`
  - Variation: `ssh -p 2222 user@192.168.1.1` (when SSH uses non-default port)

- **whoami**: Displays the **current user** identity.
  - _Example_: `whoami`

- **adduser**: Creates a new user + home folder + asks for password and other info (easy and beginner-friendly).
  - _Example_: `sudo adduser networkchuck`

- **useradd**: Lower-level command to create user. Does NOT create home folder by default (you must add -m flag). Used more in scripts/automation.
  - _Example_: `sudo useradd -m -s /bin/bash networkchuck`

- **su**: Stands for **"switch user,"** allowing you to become another specified user.
  - _Example_: `su austin`
  - Better variation (recommended): `su - austin` (loads the target user’s environment properly)

- **exit**: Used to **leave the current session** or user environment.
  - _Example_: `exit`

- **sudo**: Allows a user to **execute commands with superuser permissions**.
  - _Example_: `sudo adduser nick`

- **passwd**: Used to **change a user's password**.
  - _Example_: `passwd nick` (change own password)
  - Variation: `sudo passwd developer` (change another user’s password)

### **File and Directory Navigation**

- **ls**: **Lists all files** in the current working directory.
  - _Example_: `ls`
  - **Variation**: **ls -l**: Provides a **detailed list** format.
  - **Variation**: **ls -a**: Shows **hidden files**.
    - _Example_: `ls -la`
  - Useful variation: `ls -lh` → shows sizes in human-readable format (KB, MB, GB)

- **pwd**: Stands for **"print working directory,"** showing your current location in the file system.
  - _Example_: `pwd`

- **cd**: **Changes the directory** to a specified path.
  - _Example_: `cd /home/user/documents`
  - **Variation**: **cd ..**: Jumps **back one directory** level.
  - **Variation**: **cd**: Returns you to your **home directory** when typed alone.
  - Useful variation: `cd -` → returns to the previous directory you were in

- **clear**: **Cleans off the terminal** screen.
  - _Example_: `clear`

### **File and Directory Handling**

- **touch**: The quickest way to **create a new empty file**.
  - _Example_: `touch myfile.txt`
  - **Variation**: **touch -d**: Creates a file with a **specific date** from the past or future.
    - _Example_: `touch -d "2025-01-01" futurefile`

- **mkdir**: **Creates a new directory**.
  - _Example_: `mkdir myfolder`
  - Useful variation: `mkdir -p /path/to/deep/folder` (creates all missing parent folders)

- **cp**: **Copies** a file to a new location.
  - _Example_: `cp file.txt /home/user/folder/`
  - Variation: `cp -r source_folder destination_folder` (copy directory + contents)

- **mv**: **Moves or renames** a file.
  - _Example_: `mv oldname.txt newname.txt`

- **rm**: **Removes or deletes** a file.
  - _Example_: `rm file.txt`
  - **Variation**: **rm -r**: Recursively **deletes a directory and its contents**.
    - _Example_: `rm -r foldername`
  - Useful variation: `rm -i file.txt` (asks before deleting – safer)
  - Dangerous but common: `rm -rf /tmp/junk/` (force delete without asking)

- **rmdir**: **Removes an empty directory**.
  - _Example_: `rmdir empty_folder`

- **ln -s**: Creates a **symbolic (soft) link** to a file.
  - _Example_: `ln -s actualfile linkname`

- **find**: Searches for files and directories within a specified path.
  - _Example_: `find /home -name "myfile.txt"`
  - Useful variation: `find /var/log -name "*.log" -mtime -7` (find logs modified in last 7 days)

- **chmod**: **Changes file attributes** or permissions, such as making a file executable.
  - _Example_: `chmod +x script.sh`
  - Common server example: `chmod 644 config.yaml` (owner read/write, others read)

- **chown**: **Changes the ownership** of a file to a different user.
  - _Example_: `chown austin file.txt`
  - Common variation: `sudo chown -R www-data:www-data /var/www/html/` (change whole web folder ownership)

### **File Content Manipulation and Viewing**

- **cat**: Displays the **entire contents** of a file quickly.
  - _Example_: `cat file.txt`

- **echo**: Displays a line of text or **writes it to a file** using a right arrow.
  - _Example_: `echo "hello" > file.txt` (overwrite)
  - Variation: `echo "more text" >> file.txt` (append to end)

- **nano**: A terminal-based **text editor**.
  - _Example_: `nano file.txt`

- **vim**: An advanced **text editor**; use `i` to insert and `:wq` to save and quit.
  - _Example_: `vim file.txt`

- **shred**: **Overwrites a file** so its original contents cannot be seen.
  - _Example_: `shred secret.txt`

- **less**: Views a file **one page at a time**.
  - _Example_: `less largefile.txt`

- **head**: Shows only the **beginning** of a file.
  - _Example_: `head file.txt`
  - Variation: `head -n 20 error.log` (first 20 lines)

- **tail**: Shows only the **end** of a file.
  - _Example_: `tail file.txt`
  - Very useful variation: `tail -f /var/log/nginx/access.log` (live follow logs)

- **cmp**: Compares two files to see if they are different and identifies **where the difference is**.
  - _Example_: `cmp file1 file2`

- **diff**: Compares two files and shows **exactly what is different** between them.
  - _Example_: `diff file1 file2`

- **sort**: **Sorts file contents** alphabetically.
  - _Example_: `cat list.txt | sort`

- ** NEW – very important on servers**
- **grep**: Searches for text patterns inside files (one of the most used commands on servers).
  - _Example_: `grep "error" /var/log/app.log`
  - Variations:
    - `grep -i "failed" auth.log` (case insensitive)
    - `grep -r "password" /etc/` (search recursively in folder)

### **Networking and Downloads**

- **wget**: Used to **download files** or data from the internet.
  - _Example_: `wget http://example.com/file.txt`

- **curl**: A tool to **download data from a URL**, often used with a right arrow to save to a file.
  - _Example_: `curl http://example.com > file.txt`
  - Variation: `curl -O https://example.com/bigfile.zip` (save with original name)

- **ifconfig**: (older command) Shows **network interface configuration**.  
  Still works on many systems but is deprecated (being removed in new Linux versions).
  - _Example_: `ifconfig`

- **ip addr (or ip a)**: A Modern replacement for ifconfig to view **IP information** for interfaces.
  - _Example_: `ip addr show`
  - _Short Version_: `ip a`

- **ping**: Tests the **reachability** of a host.
  - _Example_: `ping google.com`
  - **Variation**: **ping -c**: Limits the **count of pings** sent.
    - _Example_: `ping -c 5 google.com`

- **traceroute**: Displays the **path and latency** of packets moving through the internet.
  - _Example_: `traceroute google.com`

- **netstat**: Shows network connections and open ports.  
  Deprecated on many new systems (part of net-tools package, often missing).
  - _Example_: `netstat -tulpn`

- **ss**: A **modern alternative**, faster replacement for netstat. Shows socket statistics (listening ports, connections).
  - _Example_: `ss -tulpn` (most common in servers)

- **ufw**: Stands for **"Uncomplicated Firewall,"** used to manage security rules.
  - _Example_: `sudo ufw allow 80`

- **NOTE:** In modern Linux servers, containers, and Kubernetes nodes, ifconfig and netstat are often NOT installed by default. Always prefer ip and ss commands.

### **Process and System Management**

- **ps**: Displays information about **active processes**.
  - _Example_: `ps`
  - **Variation**: **ps aux**: Shows **all running processes** with detailed information.

- **top**: Provides a dynamic, **real-time view** of active processes.
  - _Example_: `top`

- **htop**: An **interactive and prettier** version of the top command.
  - _Example_: `htop`

- **kill**: Stops a process using its **Process ID (PID)**.
  - _Example_: `kill -9 1234`

- **pkill**: Kills a process based on its **name** rather than a PID.
  - _Example_: `pkill -f scriptname`

- **systemctl**: Used to **control system services** (daemons) such as stopping or starting them.
  - _Example_: `systemctl status apache2`

- **free**: Displays the amount of **free and used memory** (RAM).
  - _Example_: `free -h` (human-readable format – recommended)

- **df**: Shows **disk space** availability on the file system.
  - **Variation**: **df -H**: Shows disk space in **human-readable** format.
  - Recommended: `df -h`

- **uname**: Displays basic **system information**.
  - **Variation**: **uname -a**: Provides **detailed system info**.

- ** NEW – very useful on servers**
- **du**: Shows disk usage of files/folders.
  - _Example_: `du -sh /var/log/` (total size of logs folder in human-readable format)

### **System Control and Utilities**

- **apt**: Package manager for **Debian-based** systems used to update and install software.
  - _Example_: `sudo apt update && sudo apt install finger`

- **man**: Opens the **manual page** for any command to show how to use it.
  - _Example_: `man cat`

- **history**: Lists the **history of all commands** previously entered in the terminal.
  - _Example_: `history`

- **reboot**: **Restarts** the machine.
  - _Example_: `sudo reboot`

- **shutdown**: **Powers off** the machine.
  - **Variation**: **shutdown -h now**: Shuts the machine down **immediately**.
