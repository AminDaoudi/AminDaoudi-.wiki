First, I installed GIT on DOCKER01 then I cloned (git clone https://github.com/AminDaoudi/SYS-265.git).

Then I created a directory structure on my github:

![image](https://github.com/AminDaoudi/AminDaoudi-/assets/89942514/3d4424f5-2d19-47e8-bca9-d35df7a134df)

Used commands: git add . | git status | git commit | git push : 

I downloaded git on wks1 and on mgmt01

For windows - Lookup git download then download windows 64 bit
For wks01 - sudo yum install git

I created pub keys:

ssh-keygen -t rsa -C "sys265"

no  passphrase (click enter)

Copy the key:

cp ~/.ssh/id_rsa.pub .

Uploaded the pub key to your repo on github: 
![image](https://github.com/AminDaoudi/AminDaoudi-/assets/89942514/8cc52776-f972-4feb-96d4-269bbb715afe)


HARDENING SCRIPT: 

![image](https://github.com/AminDaoudi/AminDaoudi-/assets/89942514/5668170e-ac99-459f-a11e-76c3f17f3c9e)

PASSWORDLESS SSH: 

![image](https://github.com/AminDaoudi/AminDaoudi-/assets/89942514/4df6e88c-dafe-4d38-8abf-23903e9bd6d5)
