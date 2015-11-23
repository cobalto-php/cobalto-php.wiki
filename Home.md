# Welcome to the cobalto-php wiki!

## Instalação do ambiente de desenvolvimento em distribuições compatíveis com Debian

### Servidor Web:

$ sudo apt-get install php5 php5-pgsql pgadmin3

$ php -S localhost:8080

### Banco de dados:

$ sudo su postgres

$ createdb cobalto-desenv

$ psql

> ALTER USER postgres WITH PASSWORD 'postgres';

> \q

Após mudar a senha do banco precisamos importar a base de dados na pasta _documentacao/dump/postgres.sql:
