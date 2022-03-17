# Instalar CeliaCity
_CeliaCity es un CMS que nace con el objetivo de brindar a las pequeñas poblaciones la capacidad de darse a conocer en la red sin necesidad de saber programar_

## Pasos 🔧
Vamos a ver los pasos necesarios para hacerlo funcionar desde 0, lo más recomendable para utilizar el CMS sin problemas es usar docker, no obstante
para las personas que quieran ejecutarlo de forma nativa también hay una guía.

```
git clone https://github.com/abdell1999/CeliaCity.git
```
```
cd CeliaCity
```
\
En el primer método de instalación haremos uso de docker, descargando en primer lugar los archivos de este [repositorio](https://github.com/abdell1999/laravel-docker). Tras descargar el repositorio cambiamos el nombre del archivo "env" por ".env", 
ahora movemos todo a la carpeta donde "CeliaCity".

```
docker compose up -d
```
\
Si queremos ejecutar el CMS en nuestra máquina directamente, sin usar docker, podemos utilizar xampp o instalar por separado php y mysql.
Independientemente de que usemos xampp o no, debemos descargar e instalar [composer](https://getcomposer.org/).

```
cd CeliaCity
```
```
composer install
```
```
cp .env.example .env
```
```
php artisan key:generate
```
\
Para evitar cualquier problema, importamos los archivos sql adjuntados en la base de datos.


