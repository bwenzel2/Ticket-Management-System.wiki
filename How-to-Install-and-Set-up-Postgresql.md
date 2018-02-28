# How to Install and Set up Postgresql

Next we will set environment variables on your local system to store your database credentials. This is a security measure that will avoid accidentally uploading your credentials to version control.

In your terminal, type the following command:

> `nano ~/.bash_profile`

Scroll down to the very end of the file by using the arrow key. Copy and paste these two lines at the end of the file, substituting your username and password after the equals sign (no single or double quotes!):

> `export EASYTICKET_DB_USER=username`

> `export EASYTICKET_DB_PASS=password`

Hit control-o and then the Enter key to save your changes.