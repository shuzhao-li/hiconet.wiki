A separate repo `hiconet-server` (evolved from cruncher) runs this as a web service.

At the moment, pipfile.lock will lock hiconet to a particular commit.
In order to update the single package of hiconet, a few hoops have to be jumped, because pipenv update <f> is broken (https://github.com/pypa/pipenv/issues/2665).
If pipenv update all pakcages (triggered by update <f>), psycopg2 will be broken.
I manually changed ref to master in pipfile.lock for Hiconet.

➜  hicoserv git:(master) ✗ pipenv --rm 
Removing virtualenv (/home/shuzhao/.local/share/virtualenvs/hicoserv-FMvnKV0c)… 

[] reinstall using modified pipfile.lock
➜  hicoserv git:(master) ✗ pipenv install 