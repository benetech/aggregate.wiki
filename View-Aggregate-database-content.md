# Viewing the database content - MySql database

Run docker images with the commands from [here - 'Docker deploy' section](https://github.com/benetech/SoldeveloODK-App/wiki/Buidling-ODK-Aggregate-for-MySQL-and-docker-with-SSL-certificate). There should be two images running: `odk_aggregate` and `mysql_odk`.

To enter docker container bash, in the docker-setup directory within the Aggregate project directory, type `sudo docker exec -t -i container_name /bin/bash`, the `container_name` should be replaced with `mysql_odk` as following: `sudo docker exec -t -i mysql_odk /bin/bash`

To enter the database itself type `mysql -u username -p` and type password. Credentials for the database created during the setup described [here - 'Building Aggregate from source files' section](https://github.com/benetech/SoldeveloODK-App/wiki/Buidling-ODK-Aggregate-for-MySQL-and-docker-with-SSL-certificate) are - `username: odk` - `mysql -u odk -p` and required `password: password`.

After entering the mysql prompt and typing `show databases;` you should see the list of databases with one being named `odk` (according to the instructions [here - 'Building Aggregate from source files' section](https://github.com/benetech/SoldeveloODK-App/wiki/Buidling-ODK-Aggregate-for-MySQL-and-docker-with-SSL-certificate)), which is the database created for the Aggregate. The structure of the database is described in the following section of this wiki page.

# Structure of the database

Structure of the database is described [here](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Database-Structure).