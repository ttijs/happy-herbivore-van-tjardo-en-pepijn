FROM php:8.2-fpm-alpine

# Update package lists and install dependencies
RUN apk update && apk add --no-cache git curl

# Install Composer globally
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Add Composer to the system PATH
ENV PATH="$PATH:/usr/local/bin"   

# uit de readme van de app
RUN composer install 
COPY .env.example .env

RUN php artisan key:generate
RUN php artisan migrate
RUN php artisan db:seed

FROM node:20-alpine

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy source and build the app
COPY . .
# RUN npm run build
RUN npm run build


# Expose Vite's default preview COPYrt
EXPOSE 8000

# Run preview and bind to 0.0.0.0
#  CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0"]
# hoeft niet, de build is gemaakt, Laravel is gestart hierboven, dat is de API voor deze build

RUN php artisan serve
