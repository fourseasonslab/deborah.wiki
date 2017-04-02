## CentOS7
```
ssh-keygen
cat ~/.ssh/id_rsa.pub
sudo yum install git
git clone git@github.com:fourseasonslab/deborah.git
git checkout develop
sudo yum install epel-release
sudo yum install nodejs
npm install
vi settings.json

sudo yum install gcc
sudo yum install wget
sudo yum install gcc-c++

node deborah.js
```

if you want to develop deborah, additional dependencies are required.
```
npm install -g typescript
```