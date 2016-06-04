# Getting Started
Crowddriven install package has two different components, Dive and Tag and are both built up on a different framework. As Crowddriven Tag is querying statistical data from the Dive database there is a need to have a minimal of importing also the dummy dive database in order to get Crowddriven Tag working. 

# Crowddriven Tag
The minimum requirements for Crowddriven Tag are at least Java 7, Maven and MySQL to run the server with Jetty in Debug mode. The script in next subsection will look for the java and mvn executables. 

## Downloading the Source code
The source code can be found on the [Github project page](https://github.com/marco4/crowddriven).

You can either clone (or fork) the repository (git clone git@github.com:marco4/crowddriven.git), or you can download the source as a ZIP file.

## Creating the Database
Crowddriven requires a MySQL database to work with and the import data set can be found via [sql file](https://github.com/marco4/crowddriven/blob/master/database%20structure.sql).

`$ mysql -u root < sql/database%20structure.sql`

As already is integrated in the sql file there is a need of one or more users who have the isAdmin in the User table needs to be active ('1').

## Adding video's
For the project we used short clips of the tv-show and categorized them per season. To start the server there need to be video's in the database. It is important to fill the table 'Video' with your own records in the MySQL database. You can find below the topic 'Backend' the structure of the table. 

### Channels
As addition you can add a category on every video in the column name 'channel' in the table 'Video'. We used this in the project to make a distinction between every season to avoid bringing spoilers to the end user. In the 'campaign-container' below components in the view directory you can find the Ajax request which channel should be loaded in the video-slider. 

An Example of loading Season 3 in the video slider:
`url: "z_videoslider?channel=s3"` means load Season 3.

## Starting Maven Jetty server
When the Mysql server is installed you need to be in the top directory of the src file. When all dependencies are properly installed you can start the server by the following command:
`mvn jetty:run`

When it is loaded succesfully you can address the server by `localhost:8080`

# Crowddriven Dive
The second part of Crowddriven is Crowddriven DIVE. To install DIVE you need to have installed:
* Apache
* PHP5
* MySQL
* cURL
* PHP APC
* A server, or container on a server to run the platform on

## Setting up your directory

After having installed all the dependencies, you will need to create a [virtual host](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts) at (for example) /var/www/DIVE/web, were the 'web' folder is going to contain all the files that are going to be served to the user.
Extract all the DIVE files in the zip to /var/www/DIVE. Then install the packages by running sudo composer.phar install or sudo composer install.

## Creating the database

Now it's time to create a [new user](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql) (or if you already have a user on MySQL, that's fine too), and [a new database](https://www.digitalocean.com/community/tutorials/how-to-create-and-manage-databases-in-mysql-and-mariadb-on-a-cloud-server), in MySQL.

Now, edit the app parameters file (/app/config/parameters.yml.dist) according to your data. Fill in the correct credentials at database_name, database_user, database_password, mailer_user, mailer_password and dive_database_host, which is a sparql endpoint needed for the queries to be sent to.

Now, to fill the database, run the schema_force.sh file by entering the sudo ./schema_force.sh.
Clear the cache by running sudo ./cache_clear.sh.

## Permissions
Edit the permissions_fix.sh file and replace on line two the %name%:www-data by your own [%user%:wwwgroup](http://www.cyberciti.biz/faq/how-to-use-chmod-and-chown-command/)
Run sudo ./permissions_fix.sh.

Now, add your ip address to the whitelist in the app_dev.php file. (/web/app_dev.php line 14)

That's it! You are now ready to run DIVE