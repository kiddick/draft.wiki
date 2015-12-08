* [source "/usr/bin/virtualenvwrapper.sh"](http://stackoverflow.com/questions/13855463/bash-mkvirtualenv-command-not-found)
* [virtualenvwrapper commands aren't working](http://stackoverflow.com/questions/12232421/virtualenvwrapper-commands-arent-working/13736980)

```
(wordcounts)[flask-by-example] $ tree -a -L 1
.
├── app.py
├── .git
├── .gitignore
├── README.md
└── requirements.txt
```
* [https://wordcountsx-stage.herokuapp.com/](https://wordcountsx-stage.herokuapp.com/)
* [https://wordcountsx-pro.herokuapp.com/](https://wordcountsx-pro.herokuapp.com/)

Difference between .bashrc and .bashrc_profile (?)

* [yum install postgresql-server
](http://www.postgresql.org/download/linux/redhat/)

```
yum install postgresql94-server postgresql94-contrib
/usr/pgsql-9.4/bin/postgresql94-setup initdb
systemctl enable postgresql-9.4.service
systemctl start postgresql-9.4.service
```

* [if you are on Ubuntu/Debian.](http://stackoverflow.com/questions/5420789/how-to-install-psycopg2-with-pip-on-python)

```sudo -u postgres psql```

* [sudo -u postgres psql postgres](http://serverfault.com/questions/110154/whats-the-default-superuser-username-password-for-postgres-after-a-new-install)

* [python - How to pip install packages according to requirements.txt from a local directory? - Stack Overflow](http://stackoverflow.com/questions/7225900/how-to-pip-install-packages-according-to-requirements-txt-from-a-local-directory)

```sudo -u postgres createuser owning_user```
* [connection - PostgreSQL error: Fatal: role "username" does not exist - Stack Overflow](http://stackoverflow.com/questions/11919391/postgresql-error-fatal-role-username-does-not-exist/18708583#18708583)

```sudo -u postgres createdb -O username dbname```

* [chmod og+X /home /home/user](http://dba.stackexchange.com/questions/54242/cannot-start-psql-with-user-postgres-could-not-change-directory-to-home-user)

```SHOW hba_file;```

<hr>
[PostgreSQL on Fedora](http://eyalgo.com/2014/03/15/postgresql-on-fedora/)

```pg_ctl start -D /var/lib/pgsql/data/```

1. Install according off doc
2. Init after installation
3. Add magic ```pg_ctl`
4. Change auth to md5
5. restart

[Postgre](https://fedoraproject.org/wiki/PostgreSQL)

```sudo systemctl (re)start postgresql```