# Welcome to the cobalto-php wiki!

## Instalação do ambiente de desenvolvimento em distribuições compatíveis com Debian

### Servidor Web:

/cobalto-php$ sudo apt-get install php5 php5-pgsql pgadmin3

/cobalto-php$ php -S localhost:8080

### Banco de dados:

/cobalto-php$ sudo su postgres

/cobalto-php$ createdb cobalto-desenv

/cobalto-php$ psql

> ALTER USER postgres WITH PASSWORD 'postgres';

> \q

/cobalto-php$ psql -e cobalto-desenv < _documentacao/dump/postgres.sql

