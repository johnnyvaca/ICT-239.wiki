Cours ICT-239

1. ARCHITECURE LAMP  
![nom de l'image1](https://github.com/johnnyvaca/ICT-239/wiki/architectureLAMP1.png)



2. desactiver root

2.1 /etc/ssh/sshd_config PermitRootLogin  no
2.2 /etc/pam.d/su
2.3 auth required pam_wheel.so