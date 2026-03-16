FROM php:8.3-fpm

# Instalacja zależności systemowych
RUN apt-get update && apt-get install -y \
    libpq-dev \
    libicu-dev \
    zip \
    unzip \
    git \
    && docker-php-ext-install pdo pdo_pgsql intl

# Instalacja rozszerzenia Redis
RUN pecl install redis && docker-php-ext-enable redis

# Instalacja Composera
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Kopiujemy pliki composer.json przed instalacją zależności, 
# aby wykorzystać cache warstw Dockera (szybsze budowanie)
COPY composer.json composer.lock ./

# Instalujemy zależności z composer.json
# Uwaga: jeśli pliki są puste, komenda może wymagać 'composer install' 
# po skopiowaniu całego projektu
RUN composer install --no-scripts --no-autoloader

# Dodajemy opcjonalne pakiety, jeśli chcemy je mieć "na start"
RUN composer require symfony/orm-pack symfony/maker-bundle --no-scripts

# Finalna konfiguracja
RUN composer dump-autoload --optimize