Packaging hiconet - see
 https://packaging.python.org/tutorials/packaging-projects/ 

Note: changed from earlier setuptools; use find_packages:
  packages=find_packages(exclude=['datasets']),

➜  hiconet git:(master) ✗ python3 setup.py sdist bdist_wheel 
➜  hiconet git:(master) ✗ python3 -m twine upload dist/* 


➜  hiconet git:(master) ✗ git commit -am "updated setup.py"
[master af41ad0] updated setup.py 
 1 file changed, 13 insertions(+), 13 deletions(-)
➜  hiconet git:(master) ✗ git push -u github_hiconet master 
...
To https://github.com/shuzhao-li/hiconet.git 
   67365c1..af41ad0  master -> master
Branch 'master' set up to track remote branch 'master' from 'github_hiconet'. 
