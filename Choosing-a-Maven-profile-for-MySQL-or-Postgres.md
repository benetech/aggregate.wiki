Depending on whether you are working with MySQL or Postgres, you will want to set an environment variable so that you can use the default Maven commands and still work with your desired database.

To use MySQL:

```shell
export DB_CONFIG=mysql
```

Currently if the variable is unset or anything other than ```mysql``` Maven will use postgres.

## Why environment variables?
We needed an approach that we could set in a continuous integration environment like Jenkins.

## Why not just directly call the Maven profile from the command line?
Using an environment variable instead allows us to unambiguously activate the MySQL or Postgres profile in the parent POM and all of its children.  