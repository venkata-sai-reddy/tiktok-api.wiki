Welcome to the tiktok-api wiki!
Local Setup:
1. Install MySQL in local machine
2. Create an Database name "tiktok" by executing the database queries. https://github.com/venkata-sai-reddy/tiktok-api/wiki/Database-Create-Query
3. Add the user privileges by executing the privileges query (Don't forget to create your password). https://github.com/venkata-sai-reddy/tiktok-api/wiki/Database-User-Privileges   
3. Clone the Project from the git repo : https://github.com/venkata-sai-reddy/tiktok-api
4. Go to the project base package and Create an Virtual environment
5. In terminal "pip install" to install the project packages
6. Check the Database connection Open "settings.py" and uncomment the "Local Database" config details (don't forget to change the password) and comment the "server Database" config details.
7. Check Database connection success by running "python manage.py dbshell".
8. Once db is connected run python manage.py runserver, application will be started.