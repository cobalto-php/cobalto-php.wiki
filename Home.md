# Welcome to the cobalto-php wiki!

## Instalação do ambiente de desenvolvimento em distribuições compatíveis com Debian

### Servidor Web:

$ sudo apt-get install php5


$ php -S localhost:8080

### Banco de dados:

#instala aplicativos:

sudo apt-get install postgresql php5-pgsql pgadmin3

#configura senha do usuário postgres:

echo "ALTER USER postgres WITH PASSWORD 'cophp';" | sudo su postgres -c "psql"
