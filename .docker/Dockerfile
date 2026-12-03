FROM php:7.4-apache

COPY --from=composer/composer:2-bin /composer /usr/local/bin/composer

# Включить mod_rewrite
RUN a2enmod rewrite

# Archived Debian Bullseye repositories
RUN printf '%s\n' \
    'deb [check-valid-until=no] https://archive.debian.org/debian bullseye main' \
    'deb [check-valid-until=no] https://archive.debian.org/debian-security bullseye-security main' \
    > /etc/apt/sources.list \
    && rm -f /etc/apt/sources.list.d/debian.sources \
    && rm -rf /var/lib/apt/lists/*

# Установить зависимости и PHP-расширения (Laravel 8 требует больше)
RUN apt-get update && apt-get install -y \
    libzip-dev \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    zip \
    unzip \
    git \
    curl \
    mariadb-client \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install pdo pdo_mysql zip gd \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Копируем конфиг Apache
COPY .docker/000-default.conf /etc/apache2/sites-available/000-default.conf

# Закомментировать глобальный DocumentRoot
RUN sed -i 's|DocumentRoot /var/www/html|#DocumentRoot /var/www/html|g' /etc/apache2/apache2.conf

WORKDIR /var/www/html

