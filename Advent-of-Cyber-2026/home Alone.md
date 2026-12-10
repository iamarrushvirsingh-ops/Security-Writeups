# Introduction

- With Wareville deserted, McSkidy has spent the last few hours doing the least glamorous job in cybersecurity: an inventory.
- If she's going to defend this town alone, she needs to know exactly what's plugged in, what's running, and what can be weaponized.
- One machine at a time, she's been walking the Wareville Data Centre, cataloguing everything into her SOC inventory.
- Most of it was exactly what she'd expect.
- But then she spots something tucked in the back corner: an old test machine, dusty, quiet, clearly not touched in a long time.
- She still has the login for it, from... whenever this was. She can't quite remember.
- This is a technical room, for which you will have to connect through SSH.
- The credentials to connect via SSH will be provided in the room itself.
- 
# Old Ghosts

### whoami?

- It lets you know which user you are logged in as right now.
- Like root or any other user on the system.
- note : `su` helps you change the user .

### pwd

- It prints the current working directory you are in.
- Basically, it gives you the path of the place you are in, in the file system.
- You can use `ls` to list all the directories and files in your working directory.
- Note : `ls -a` lists even the hidden files of the present working directory.

### Wait, I Know You

- `hostname` is the command that tells you the name given to the machine on the network.
-  `uptime` tells you how long the system has been running since it last booted, plus how many users are logged in and how busy it is.
- Add `-p` ("pretty") for a plain-English version if the default format looks a bit cryptic.
- _McSkidy_ found out that the machine she was enumerating had been up for more than 1 year and yet was completely unattended by her.
### The Old Note

- Here _McSkidy_ is trying to read a file (old note) that she left for herself in the past.
- To print out a file's contents in the terminal, use the `cat` command.
- `cat` stands for concatenate.
- In case the file is too huge and you don't want to flood your terminal with the output, use the `less` command.

```shell-session
mcskidy@ECTO1-WEB:~$ cat notes.txt
2025-11-02 23:07
starting development
TODO: think of a name

2025-11-09 21:47
things are not great, branching is horrible
might need to use regex
thought of calling it ELIZA but could be misleading
TECHNO does not sound right either
TODO: find a proper name

2025-11-15 01:17
it does something, not sure what
answers are all over the place
named it ECTO1 in the end, it sounds nice
TODO: polish the interface

2025-11-16 16:40
milk
potatoes
eggs
candy
TODO: use a real grocery list app

2025-11-30 11:56
leaving everything running before the holidays
hope nothing breaks
TODO: add guardrails
```

- _McSkidy_ discovers that the machine she is enumerating is her project, and she had completely forgotten about it after last year's incident.
- The old note also mentions that the last task she planned was to apply guardrails to the machine.
### A Quick System Check

- `lsb_release -a` prints details about the specific Linux distro installed.
- The `-a` flag just means print all available details.
- `free` is a command that shows system memory (RAM) and how much of it is being used.
- `df -h` is similar to `free`, but it works for hard disk details.
- The `-h` flag means human-readable output, which just makes the output easy for humans to read.
-  `systemctl status <service>` shows you whether a specific background service is running, and since when.
- If the output drops you into a scrollable view instead of returning straight to your prompt, press `q` to get back out.
- Running the command with no parameters will display the overall runtime status of the system.

```shell-session
mcskidy@ECTO1-WEB:~$ systemctl status
● ECTO1-WEB
    State: degraded
    Units: 421 loaded (incl. loaded aliases)
     Jobs: 0 queued
   Failed: 1 units
    Since: Sun 2025-11-02 20:07:44 UTC; 376 days ago
  systemd: 255.4-1ubuntu8.16
   CGroup: /
           ├─init.scope
           │ └─1 /sbin/init
           ├─system.slice
           │ ├─acpid.service
           │ │ └─574 /usr/sbin/acpid
           │ ├─apache2.service
           │ │ ├─693 /usr/sbin/apache2 -k start
[...]

mcskidy@ECTO1-WEB:~$ systemctl status apache2
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Sun 2025-11-02 20:07:58 UTC; 376 days ago
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 693 (apache2)
      Tasks: 56 (limit: 494)
     Memory: 8.0M (peak: 8.7M)
        CPU: 201ms
     CGroup: /system.slice/apache2.service
             ├─693 /usr/sbin/apache2 -k start
             ├─695 /usr/sbin/apache2 -k start
             ├─696 /usr/sbin/apache2 -k start
             └─697 /usr/sbin/apache2 -k start
```

- She found out that she left a web server running.
- She needs to enumerate that server more.
### Finding the Ghost

- _McSkidy_ switched to the web server to dig into it deeper.
- Use the `cd` command to change directories (folders in Linux).
- Apache's default web content lives under `/var/www/` and that's the natural place to start looking for whatever this server is actually running.

```
mcskidy@ECTO1-WEB:~$ cd /var/www/  

mcskidy@ECTO1-WEB:/var/www$ ls 
ecto1 html  

mcskidy@ECTO1-WEB:/var/www$ cd ecto1 
 
mcskidy@ECTO1-WEB:/var/www/ecto1$ ls 
call-ecto1.sh index.html quotes.txt

```

- Bash scripts are files containing a series of commands like the ones you have used so far.
- They are denoted by the `.sh` extension, are coloured in green on certain terminals, and have the execute permission set.
- _McSkidy_ notices that `call-ecto1.sh` is an executable script rather than a webpage.
- She tries to understand further what the script does.
-  The pipe character `|` is used to combine two or more commands and, in this way, the output of the first command acts as the input to the second command, and then the output from that command goes to the next command, and so on.
- In this case, you will pipe the output of `cat` as input for `less` so that you can scroll up or down using the arrow keys. To exit, press `q`.


    **ANS** 
    `THM{m3rry_chr1stm4s_mcsk1dy}`

# Epilogue

- There are some room suggestions on THM that build your understanding along the same lines.