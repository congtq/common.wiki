```bash
#!/usr/bin/env bash
exit

# unable to sudo after change file limit sudo pam_open_session Permission denied policy plugin failed session initialization limits

# "sudo: pam_open_session: Permission denied"
# "sudo: policy plugin failed session initialization"



printf "\n\n\n\n" && ulimit -n

sudo rsync -avt /etc/sysctl.conf /etc/sysctl.conf.org
TEMP_BASH_HERE_DOCUMENT=$(cat <<'BASH_HERE_DOCUMENT'
fs.nr_open=9999999
fs.file-max=9000000
BASH_HERE_DOCUMENT
)
sudo bash -c "echo '${TEMP_BASH_HERE_DOCUMENT}' >> /etc/sysctl.conf"
printf "\n\n\n\n" && cat /etc/sysctl.conf

printf "\n\n\n\n" && ulimit -n

printf "\n\n\n\n" && sudo shutdown -r 0



printf "\n\n\n\n" && ulimit -n

sudo rsync -avt /etc/security/limits.conf /etc/security/limits.conf.org
TEMP_BASH_HERE_DOCUMENT=$(cat <<'BASH_HERE_DOCUMENT'
*                soft    nofile          2000000
*                hard    nofile          2000000
root             soft    nofile          2000000
root             hard    nofile          2000000
BASH_HERE_DOCUMENT
)
sudo bash -c "echo '${TEMP_BASH_HERE_DOCUMENT}' >> /etc/security/limits.conf"
printf "\n\n\n\n" && cat /etc/security/limits.conf

printf "\n\n\n\n" && ulimit -n

printf "\n\n\n\n" && sudo shutdown -r 0



printf "\n\n\n\n" && ulimit -n
```