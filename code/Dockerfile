# Stage 1: Node.js for Vite assets
FROM node:20-alpine AS node-assets
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: PHP Runtime
FROM php:8.3-fpm-alpine

# Install system dependencies & PHP extensions for SQLite
RUN apk add --no-cache \
    nginx \
    supervisor \
    libpq-dev \
    libxml2-dev \
    sqlite-dev \
    unzip

# Fixed the line break syntax here
RUN docker-php-ext-install bcmath && \
    docker-php-ext-install pdo_sqlite

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www

# Copy project files
COPY . .
# Copy built assets from Stage 1
COPY --from=node-assets /app/public/build ./public/build

# Install PHP dependencies
RUN composer install --no-interaction --optimize-autoloader

# Set permissions for SQLite and Storage
RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache /var/www/database

# Expose port 8000
EXPOSE 8000

# Script to handle migrations and start the server
# Using 'touch' ensures the database file exists before migrating
CMD touch database/database.sqlite && \
    php artisan migrate --force && \
    php artisan db:seed --force && \
    php artisan serve --host=0.0.0.0 --port=8000
