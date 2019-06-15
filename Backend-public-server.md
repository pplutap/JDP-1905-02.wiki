## Backend github
* Backendis stored in: https://github.com/pplutap/JDP-1905-02

* Backend Heroku github: https://git.heroku.com/immense-lowlands-62894.git

* Backend server available on: https://git.heroku.com/immense-lowlands-62894.com

## Publish changes on fronend

In case any changes will be done in front-ens project, in addition to publishing changes on https://github.com/pplutap/JDP-1901-01_front you should synchronize changes with heroku. Do that aftter your chenges are merged to master on https://github.com/pplutap/JDP-1905-02

### 1st connection with heroku
1. Install Heroku CLI, if you don't have one https://devcenter.heroku.com/articles/heroku-cli
2. Open back-end project in your IDE
3. In terminal connect to remote heroku git with front-end by typing: git remote add heroku  https://git.heroku.com/immense-lowlands-62894.git
4. Check remote status by typing: git remote -v. If heroku remote is there you are successfully connected

### publishing changes on heroku
Before publish changes on heroku add below to application.properties
```
spring.jpa.database=postgresql
spring.datasource.url=${JDBC_DATABASE_URL}
spring.datasource.username=${JDBC_DATABASE_USERNAME}
spring.datasource.password=${JDBC_DATABASE_PASSWORD}

```
Comment at the same time:
```
#spring.jpa.database=mysql
#spring.datasource.url=jdbc:mysql://localhost:3306/kodilla_project?serverTimezone=Europe/Warsaw&useSSL=False
#spring.datasource.username=kodilla_user
#spring.datasource.password=kodilla_password

```
Use:
1. git add. - to add all not added files to heroku git
2. git commit -m "your commit description" - to commit changes
3. git push heroku master - to push changes to heroku


Whenever colaboration on heroku app will be needed 
1. create account on heroku if you don't have one
2. ask aawoznia26 to grant access to https://git.heroku.com/immense-lowlands-62894.com