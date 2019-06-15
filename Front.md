## Frontend github
* Frontend is stored in: https://github.com/pplutap/JDP-1901-01_front

* Frontend Heroku github: https://git.heroku.com/glacial-reef-77706.git

* Frontend server available on: https://glacial-reef-77706.herokuapp.com

## Publish changes on fronend

In case any changes will be done in front-end project, in addition to publishing changes on https://github.com/pplutap/JDP-1901-01_front you should synchronize changes with heroku. Do that after your changes are merged to master on https://github.com/pplutap/JDP-1901-01_front

### 1st connection with heroku
1. Install Heroku CLI, if you don't have one https://devcenter.heroku.com/articles/heroku-cli
2. Open front-end project in your IDE
3. In terminal connect to remote heroku git with front-end by typing: git remote add heroku https://git.heroku.com/glacial-reef-77706.git
4. Check remote remote status by typing: git remote -v. If heroku remote is there you are successfully connected

### publishing changes on heroku
Use:
1. git add. - to add all not added files to heroku git
2. git commit -m "your commit description" - to commit changes
3. git push heroku master - to push changes to heroku


Whenever colaboration on heroku app will be needed 
1. create account on heroku if you don't have one
2. ask aawoznia26 to grant access to https://github.com/pplutap/JDP-1901-01_front