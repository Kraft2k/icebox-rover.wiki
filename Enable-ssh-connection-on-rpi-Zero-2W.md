### To enable ssh connection edit file sshd_config


cd /etc/ssh

vim sshd_config

_________________________________________________________________


#Authentication:

#LoginGraceTime 2m

PermitRootLogin prohibit-password

................

#To disable tunneled clear text passwords, change to no here!

PasswordAuthentication yes

#PermitEmptyPasswords no

#Change to yes to enable challenge-response passwords (beware issues with

#some PAM modules and threads)

KbdInteractiveAuthentication yes

______________________________________________________________________

sudo systemctl restart ssh

sudo systemctl restart sshd