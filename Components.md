# Components of a Sahana instance

The following diagram illustrates the structure and components of a Sahana instance, as well as the order in which they should be installed and configured.

![Architecture of a Sahana Eden instance](https://cloud.githubusercontent.com/assets/1257183/17529377/50c89e66-5e73-11e6-919f-43f1204e1864.png)

>- The components in the **pink** boxes are _required_ for **all** Sahana installations.
>- The _additional_ components in the **grey** boxes are **recommended** for production systems.

## 1. Python

Sahana is mainly written in the Python programming language - and in order to run Python programs, you need a **Python Interpreter** (Python 2.7).

Sahana also requires a number of **Python Libraries** to be installed on the system:

- **lxml** for XML export/import
- **Shapely** for GIS Features
- **ReportLab** for PDF output
- **PIL Python Image Library** for PDFs
- **dateutil**
- **xlwt** and **xlrd** for import/export of MS Excel Spreadsheets

If you want to use Sahana with an external database system (MySQL or PostgreSQL), you will additionally need one of these:

- **MySQLDB** for MySQL, or
- **Psycopg2** for PostgreSQL

## 2. Git

Sahana's program code is provided on [GitHub](http://github.com/sahana/eden).

To **install** Sahana (and for later code upgrades) you need a tool called **Git** that can access the GitHub repository and manage the different versions.

## 3. web2py

**Web2py** is the web application framework that runs Sahana. It is also written in Python, and like Sahana available on GitHub.

To run Sahana, you need the **2.14.6-stable version of web2py** (release), including its **PyDAL** component for database access.

## 4. Sahana Eden

Obviously, you will need **Sahana** itself ;)

The current Sahana code project is called "Eden", and this is what we install.

## 5. Database System (for production)

Python comes with a built-in database system called SQLite.

**SQLite** is sufficient for a local instance with only a single user at a time, e.g. if you want to **develop** or test Sahana, or if you're primarily using it **offline** in the field. To use Sahana with SQLite, there is nothing you need to install.

However, for a multi-user **production server**, you should install an external database system, i.e. either **MySQL** or **PostgreSQL**.

PostgreSQL additionally provides the _PostGIS_ extension to speed up mapping tasks, which makes it the database system of choice for most Sahana production systems.

## 6. Web Server (for web access)

If you are planning to have users **accessing your Sahana instance from remote**, i.e. via the internet (world wide web) or an intranet, then you need a **web server** - i.e. a component that delivers web contents over the network.

The web2py framework comes with a **built-in web server** (Rocket), which is sufficient for developing Sahana or running local/offline instances, but lacks many of the configuration options that are needed in most production environments. Therefore, you should install and configure a separate web server to deliver the Sahana contents over the web.

Recommended front-end web servers for Sahana production systems are either **Cherokee** or **Apache HTTPd**, with their corresponding WSGI modules (Apache mod_wsgi, or Cherokee uWSGI respectively).