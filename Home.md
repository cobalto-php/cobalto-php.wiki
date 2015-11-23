# Welcome to the cobalto-php wiki!

## Instalação do ambiente de desenvolvimento em distribuições compatíveis com Debian

### Servidor Web:

$ sudo apt-get install php5 php5-pgsql pgadmin3


$ php -S localhost:8080

### Banco de dados:

echo "ALTER USER postgres WITH PASSWORD 'postgres';" | sudo su postgres -c "psql"
