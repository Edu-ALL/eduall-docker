FROM php:8.4-fpm-alpine

RUN apk add --no-cache curl bash libpng-dev libjpeg-turbo-dev libwebp-dev freetype-dev \
    libzip-dev oniguruma-dev icu-dev zip unzip nano nodejs npm \
    && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install pdo pdo_mysql bcmath gd zip mbstring intl pcntl

WORKDIR /eduall-academy-staging

COPY ./src /eduall-academy-staging/
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

EXPOSE 9000
CMD ["sh", "-c", "php-fpm"]
