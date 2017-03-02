## Re-install war to Tomcat and restart Tomcat 
Use this after a build to reinstall the war to your Tomcat instance

```shell
export CATALINA_HOME=~/tomcat/postgres-apache-tomcat-8.5.11
export JDBC_URL='jdbc:postgresql://localhost/odk_dev?autoDeserialize=true'
export JDBC_USERNAME='odk_dev' 
export JDBC_PASSWORD='odk_dev'
export JDBC_SCHEMA='odk_dev' 
pushd $CATALINA_HOME/bin
echo Shutting down tomcat...
./shutdown.sh
echo Deleting logs..
rm $CATALINA_HOME/logs/*
echo Sleeping...
sleep 30
echo Starting tomcat...
./startup.sh
popd
tail -f $CATALINA_HOME/logs/catalina.out
```