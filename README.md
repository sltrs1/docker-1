# Создание своего Docker-контейнера с nginx
Этот файл описывает команды для работы с Docker-контейнером, содержащим nginx

## Структура проекта
my-nginx-site/ # корневой катлог

my-nginx-site/Dockerfile # Инструкция для сборки образа

my-nginx-site/README.md # Этот файл

my-nginx-site/site/ # Каталог со статикой

my-nginx-site/site/index.html # Отображаемая страница

## Комадны для работы

### 1. Сборка Docker-образа
cd /path/to/Dockerfile

docker build -t my-nginx .

### 2. Запуск контейнера
docker run -d -p 8080:80 --name nginx-server my-nginx

### 3. Остановка контейнера
docker stop nginx-server

## Проверка работоспособности
Для проверки работы контейнера необходимо после запуска контейнера обратиться по адресу http://localhost:8080 при помощи браузера или curl. В случае успеха будет получена web-страница, находящаяся в каталоге site.
