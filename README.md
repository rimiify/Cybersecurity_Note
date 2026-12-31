# OverTheWire Bandit: Levels 0 to 19

| Level and question | Syntax | Output / password | Command notes |
|---|---|---|---|
| **0→1:** read `readme` | `cat readme` | Password for bandit1 | `cat` prints a file |
| **1→2:** file named `-` | `cat ./-` | Password for bandit2 | `./` stops `-` being read as keyboard input |
| **2→3:** spaces in filename | `cat "./--spaces in this filename--"` | Password for bandit3 | Quotes keep the name together |
| **3→4:** hidden file | `cd inhere; ls -a; cat ...Hiding-From-You` | Password for bandit4 | `ls -a` shows hidden files |
| **4→5:** only readable file | `file ./*` then `cat ./<file>` | Password for bandit5 | `file` shows the data type |
| **5→6:** 1033 bytes, not executable | `find . -type f -size 1033c ! -executable` | File path, then password | `c` = bytes, `!` = not |
| **6→7:** file somewhere on server | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | `/var/lib/dpkg/info/bandit7.password` | `2>/dev/null` hides errors |
| **7→8:** word next to "millionth" | `grep 'millionth' data.txt` | Password for bandit8 | `grep` finds matching lines |
| **8→9:** line occurring once | `sort data.txt \| uniq -u` | Password for bandit9 | `uniq` needs sorted input |
| **9→10:** text after `=` signs | `strings data.txt \| grep '==='` | Password for bandit10 | `strings` pulls readable text |
| **10→11:** Base64 data | `base64 -d data.txt` | Password for bandit11 | `-d` decodes |
| **11→12:** ROT13 | `cat data.txt \| tr 'A-Za-z' 'N-ZA-Mn-za-m'` | [hidden] | `tr` swaps characters |
| **12→13:** repeatedly compressed hexdump | `xxd -r data.txt > data`, then `file`, `mv`, `gunzip`/`bunzip2`/`tar -xf` | Password for bandit13 | Repeat until ASCII text |
| **13→14:** SSH key login | `scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .` then `ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220` | Logged in as bandit14 | `scp` copies, `-i` uses a key; `chmod 600` protects it |
| **14→15:** send password to port 30000 | `cat /etc/bandit_pass/bandit14 \| nc localhost 30000` | Password for bandit15 | `nc` sends text to a port |
| **15→16:** send it over SSL | `openssl s_client -connect localhost:30001 -quiet` | Password for bandit16 | Encrypted connection |
| **16→17:** find the right port | `nmap -sV -p 31000-32000 localhost`, then `openssl s_client` | Private key for bandit17 | `-sV` identifies services |
| **17→18:** changed line | `diff passwords.old passwords.new` | [hidden] | `>` marks the new file's line |
| **18→19:** login logs you out | `ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"` | Password for bandit19 | Runs one command remotely |
