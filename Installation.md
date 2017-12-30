# Host Requirements (Prerequisites)
- Git
- Vagrant

# Development
## Get the Code
```
git clone https://github.com/rhodges/Shikari.git
```
## Boot Your VM
```
cd Shikari
vagrant up
vagrant ssh
```
## Install Server Requirements
(TODO: Put this in a vagrant provisioning script)
```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install python3-pip -y
sudo apt-get install build-essential libssl-dev libffi-dev python-dev -y
sudo apt-get install python3-venv -y
cd /usr/local/apps/
python3 -m venv env
source env/bin/activate
pip3 install --upgrade pip
pip install -r requirements.txt
```
## Run Dev Server
```
cd /usr/local/apps/Shikari/
python manage.py runserver 0:8000
```
## Open Page
[http://localhost:8000](http://localhost:8000)

