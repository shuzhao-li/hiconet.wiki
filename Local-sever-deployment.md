Local server based on Django and cruncher.

- Optional: Install the PostgreSQL database (or get a connection string to one that is already running somewhere you can access)
- Install RabbitMQ (or get a connection string to one that is already running somewhere you can access)
- Make sure you have Python 3.7 installed (not Anaconda) and do a python -m pip install pipenv.  You may need to use "python3" instead of "python" depending on your OS.

- Navigate to the directory where you cloned or unzipped the files.  Run pipenv install which will look for and find the "Pipfile" and install everything required for you.  Let me know if you have trouble with this step as I've only tested it on Heroku and my local laptop, both of which are running Linux.  There may be additional things we'd need to tweak for Windows or Mac OS.

- Set up environment variables.  The easiest way to do this is to put these all in file called .env at the root of the project, and pipenv will see it automatically.  The following values need to be added:
CELERY_BROKER_URL=<connection string to RabbitMQ> (this will default to localhost on port 5672 if not set)
DATABASE_URL=<connection string to PostgreSQL database> (if not set, this will use a local sqlite3 database instead of Postgres)
DJANGO_DEBUG=TRUE (if you want to run in debug mode locally for testing)
DJANGO_SECRET_KEY=<long random string for security - locally testing this can just be anything if not empty>

- "pipenv" will set up a virtual environment for you and install all the dependencies.  You can start a shell in the new virtual environment by running "pipenv shell" within that directory, and pipenv will start a new shell in the virtual environment with the environment variables from .env loaded and access to all the Python dependencies.


- after you complete all the setup / installation steps, but before you start the Celery worker or the Django app, you need to run the following:
python manage.py migrate
This will connect to the database you have specified in your connection string (or the local sqlite3 one) and run all the data migration scripts in Django (creates tables, etc.) so the database will be set up and ready to go. 


- Start the Celery worker in the background (or just do another "pipenv shell" in a second terminal window somewhere):  celery -A cruncher worker -l info
- Start the web application / front end:  python manage.py runserver --nostatic
- You can then access the local version of the web application at http://127.0.0.1:8000 (or http://localhost:8000/ on most OSes)
- Both the Celery worker and the Django web application can be shut down by pressing Ctrl-C in the terminal.


NOTE:  For the celery worker, you should see something like this that indicates Celery started correctly:

 -------------- celery@Rivet-Linux v4.2.2 (windowlicker)                                       
---- **** -----                                                                                
--- * ***  * -- Linux-4.4.0-142-generic-x86_64-with-Ubuntu-16.04-xenial 2019-04-11 15:53:36    
-- * - **** ---                                                                                
- ** ---------- [config]                                                                       
- ** ---------- .> app:         cruncher:0x7f7de696c748                                        
- ** ---------- .> transport:   amqp://guest:**@localhost:5672//                               
- ** ---------- .> results:                                                                    
- *** --- * --- .> concurrency: 8 (prefork)                                                    
-- ******* ---- .> task events: OFF (enable -E to monitor tasks in this worker)                
--- ***** -----                                                                                
-------------- [queues]                                                                       
               .> celery           exchange=celery(direct) key=celery                         
                                                                                              
                                                                                              
[tasks]
 . cruncher.celery.debug_task
 . cruncher.hiconet.tasks.process_data

[2019-04-11 15:53:37,160: INFO/MainProcess] Connected to amqp://guest:**@127.0.0.1:5672//

For the web application, you should see something like the following:
Performing system checks... 

System check identified no issues (0 silenced). 
April 11, 2019 - 16:03:06 
Django version 2.1.7, using settings 'cruncher.settings' 
Starting development server at http://127.0.0.1:8000/ 
Quit the server with CONTROL-C.

-------------------------------------------------
Setting up HiCoNet Server on VM by Steve P. -
https://github.com/steviep42/immport/wiki/Setting-Up-Cruncher-on-AWS





