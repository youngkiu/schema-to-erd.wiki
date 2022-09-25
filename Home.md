Welcome to the schema-to-erd wiki!

```shel
$ wget http://downloads.mysql.com/docs/sakila-db.tar.gz
$ tar -xzf sakila-db.tar.gz
$ npx schema-to-erd  -s ./sakila-db/sakila-schema.sql
$ npx puml-to-png ./sakila-db/sakila-schema.puml
$ open ./sakila-db/sakila-schema.png
```