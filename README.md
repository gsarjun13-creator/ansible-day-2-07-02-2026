# ansible-day-2-07-02-2026

nano ~/.ssh/config

Host ec2
    HostName 98.88.23.154
    User ubuntu
    IdentityFile ~/.ssh/aws-login-29-05-2025.pem

cntrl o enter cntrl x
ssh ec2


for verifing ssh connection
ssh -i ~/.ssh/aws-login-29-05-2025.pem ubuntu@98.88.23.154

for grouping servers and getting connected in WSL
[db]
98.88.23.154

[app]
107.22.138.71

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/home/gsum/.ssh/aws-login-29-05-2025.pem
ansible_python_interpreter=/usr/bin/python3

for checking ping db
ansible -i inventory.ini -m ping db

for checking app
ansible -i inventory.ini -m ping app

