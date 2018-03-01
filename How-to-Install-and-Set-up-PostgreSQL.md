### 1. Install and Set Up PostgreSQL

[Download PostgreSQL](https://www.postgresql.org/download/) and install it.

In your terminal, type the following command:

> `sudo -u postgres psql`

And type your local administrator password when prompted (you will need to enter your password twice).

This will open up the postgresql commandline interface. 

### 2. Create a PostgreSQL User and Database

Now in the postgresql commandline interface, create a user by entering the following command, replacing username with your desired username, and password with your desired password (keep the single quotes around your password):

> `CREATE USER username WITH LOGIN PASSWORD 'password';`

Next create a database, let's call it tickets_db. Again, replace username with the username you entered in the previous command:

> `CREATE DATABASE tickets_db;`

Now give your username ownership of the database you just created. Again, replace username with your username:

> `GRANT ALL PRIVILEGES ON DATABASE tickets_db TO username;`

That does it! Exit the postgresql prompt by typing the following command:

> `\q`

### 3. Install psycopg2

This is a layer that allows Django to interact with the postgresql database. Make sure your virtual environment for the project is activated first, and then install psycopg2 in it by typing the following command:

> `pip install psycopg2`

### 4. Set Environment Variables for Credentials

The next step is to set environment variables on your local system to store your database credentials. This is a security measure that will avoid accidentally uploading your credentials to version control.

In your terminal, type the following command:

> `nano ~/.bash_profile`

Scroll down to the very end of the file by using the arrow key. Copy and paste these two lines at the end of the file, substituting your username and password after the equals sign (no single or double quotes!):

> `export EASYTICKET_DB_USER=username`

> `export EASYTICKET_DB_PASS=password`

Hit control-o and then the Enter key to save your changes.

You will need to close and reopen your terminal for those variables to be loaded into your environment. Alternatively, type both of the lines above directly into your commandline, again substituting your credentials where needed.

### 5. Initialize the Database

> `python manage.py migrate --fake`

> `python manage.py makemigrations`

> `python manage.py migrate`

And that's it! Start the Django server and you should be good to go!