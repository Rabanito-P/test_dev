FROM php:8.2-cli

WORKDIR /workspace

# Instalar extensiones necesarias y utilidades
RUN apt-get update && apt-get install -y \
    unzip git curl libzip-dev \
    && docker-php-ext-install pdo_mysql mysqli zip \
    && rm -rf /var/lib/apt/lists/*

# Instalar Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Puerto opcional si quieres levantar servidor PHP embebido
EXPOSE 8000
