[virtualenvwrapper 4.7.1.dev3 — virtualenvwrapper 4.7.1.dev3 documentation](http://virtualenvwrapper.readthedocs.org/en/latest/)

Install via ```sudo apt-get install virtualenvwrapper```.

On Ubuntu find virtualenvwrapper.sh into ```/usr/local/binvirtualenvwrapper.sh```

Add to ```.bashrc```
```
export WORKON_HOME=$HOME/.virtualenvs
source /usr/local/bin/virtualenvwrapper.sh
```

To reload current shell:
```
source ~/.bashrc
```

Remove virtualenv:
```
rmvirtualenv ENVNAME
```

Exit from virtualenv:
```
deactivate
```

Postactivate. Automate some actions, add environment variables.
```
vi $VIRTUAL_ENV/bin/postactivate
````