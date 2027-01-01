# OverTheWire Bandit: Full Playthrough (Levels 0 to 33)

| Level | Challenge | Key command(s) | Core lesson |
|---|---|---|---|
| 0→1 | Read a file | `cat readme` | Basic file reading |
| 1→2 | Filename starts with `-` | `cat ./-` | `./` stops `-` being read as an option |
| 2→3 | Filename has spaces | `cat "./name with spaces"` | Quotes keep a name together |
| 3→4 | Hidden file | `ls -a` | Dot-files don't show by default |
| 4→5 | Find the readable file | `file ./*` | `file` checks real file type |
| 5→6 | Find by size and permission | `find . -size 1033c ! -executable` | `find` filters by file properties |
| 6→7 | Find anywhere on the system | `find / -user X -group Y -size Zc 2>/dev/null` | Search the whole filesystem; hide errors |
| 7→8 | Find a word in a file | `grep 'word' file` | `grep` searches text |
| 8→9 | Find the one unique line | `sort file \| uniq -u` | `uniq` needs sorted input first |
| 9→10 | Find text in binary data | `strings file \| grep '==='` | `strings` extracts readable text |
| 10→11 | Base64 data | `base64 -d file` | Decoding, not encryption |
| 11→12 | ROT13 | `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | Letter substitution cipher |
| 12→13 | Repeated compression | `xxd -r`, `file`, `mv`, `gunzip`/`tar -xf` (repeat) | File type ≠ file extension |
| 13→14 | SSH key login | `scp`, `chmod 600`, `ssh -i` | Key-based authentication |
| 14→15 | Send password to a port | `nc localhost PORT` | Raw TCP connections |
| 15→16 | Send over encryption | `openssl s_client -connect host:port` | SSL/TLS vs plain text |
| 16→17 | Find the right service | `nmap -sV -p RANGE localhost` | Port scanning and service detection |
| 17→18 | Compare two files | `diff old new` | Spotting a single changed line |
| 18→19 | Shell logs you out | `ssh user@host "command"` | Running one remote command |
| 19→20 | Setuid binary, password check | own + connect with `nc`/custom tool | Client-server password exchange |
| 20→21 | Listen and respond | `nc -lvp PORT` in one terminal, run binary in another | Acting as your own server |
| 21→22 | Read a cron job | `cat /etc/cron.d/...` | Automated scheduled tasks |
| 22→23 | Predictable filename | `echo ... \| md5sum \| cut ...` | Hashing isn't always secret |
| 23→24 | Write your own script for cron | `cat > script.sh << 'EOF'`, `chmod 777` | Exploiting a world-writable cron folder |
| 24→25 | Brute-force a PIN | `seq -w 0000 9999`, pipe into `nc` | Automating thousands of guesses |
| 25→26 | Restricted shell (pager) | Shrink terminal, `more` pauses, press `v` | Escaping via a pager |
| 26→27 | Escape vi, use setuid | `:set shell=/bin/bash`, `:shell`, `./binary` | Editor-to-shell escape + setuid |
| 27→28 | Git history | `git clone`, `git log -p` | Deleted secrets remain in history |
| 28→29 | Git branches | `git checkout <branch>` | Secrets hidden on other branches |
| 29→30 | `.gitignore` bypass | `git add -f` | Force-adding an ignored file |
| 30→31 | Missing git identity | `git config user.name/email` | Git needs an author to commit |
| 31→32 | Uppercase-only shell | `$0` | Using a shell variable to bypass a filter |

**Skills covered:** file handling, text processing, compression/encoding, networking, SSH keys, cron jobs, brute-forcing, shell escapes, privilege escalation, Git security pitfalls.
