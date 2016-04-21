# Deployment guide

## Requirements

* PHP 5.5+
* A PostgreSQL server for the application database
* Drug DB credentials
* reCAPTCHA keys
* doorbell keys

## Deployment

Copy https://github.com/Replica94/SysProjE

Make a PostgreSQL database and run the table creation queries in config/createtables.sql on it

Make reCAPTCHA keys (Google)

Change the data-sitekey in templates/register.php to match your own public reCAPTCHA key.

Change the doorbell key to your own key in public/index.php and each of the templates in templates/ 

Set the following environment variables appropriately:

* **APPDB_HOST** hostname of the application database (PostgreSQL)
* **APPDB_PORT** port of the application database
* **APPDB_USERNAME** username for the application database
* **APPDB_PASSWORD** password for the application database
* **APPDB_DATABASE** name of the database to use in the application database
* **DRUGDB_HOST** host name of the drug database (MySQL)
* **DRUGDB_PORT** port of the drug DB
* **DRUGDB_USERNAME** username for the drug database
* **DRUGDB_PASSWORD** password for the drug database
* **DRUGDB_DATABASE** name of the database to use in the drug DB
* **CAPTCHA_SECRET_KEY** secret key for reCAPTCHA

Set public/ as webroot

Medicutor should now be ready to run.
