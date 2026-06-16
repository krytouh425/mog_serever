# Берем официальный образ PHP
FROM php:8.2-cli

# Устанавливаем драйверы для работы с PostgreSQL
RUN apt-get update && apt-get install -y libpq-dev \
    && docker-php-ext-install pdo pdo_pgsql

# Устанавливаем рабочую директорию
WORKDIR /app

# Команда, которая запустит сервер Laravel при старте контейнера
CMD php artisan serve --host=0.0.0.0 --port=8000