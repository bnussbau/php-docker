FROM serversideup/php:8.5-fpm-nginx-alpine AS laravel

USER root
# Install system dependencies
RUN apk add --no-cache \
    npm \
    git \
    curl \
    zip \
    unzip \
    icu-dev \
    fontconfig \
    font-noto \
    font-noto-cjk-extra \
    font-noto-emoji \
    font-twemoji \
    imagemagick-dev \
    chromium && \
    find /usr/share/fonts -name '*CJK*' ! -name '*Medium*' -delete && \
    fc-cache -f && \
    rm -rf /var/cache/fontconfig /var/cache/apk && \
    mkdir -p /usr/src/php/ext/imagick && \
    chmod 777 /usr/src/php/ext/imagick && \
    curl -fsSL https://github.com/Imagick/imagick/archive/refs/tags/3.8.1.tar.gz | tar xvz -C "/usr/src/php/ext/imagick" --strip 1

# Environment
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
ENV PUPPETEER_DOCKER=1

# Restrict PHP-FPM to localhost
RUN printf '%s\n' '[www]' 'listen = 127.0.0.1:9000' > /usr/local/etc/php-fpm.d/zz-localhost-bind.conf

# Install PHP extensions
RUN install-php-extensions imagick intl

USER www-data

WORKDIR /var/www/html

COPY --chown=www-data:www-data ./etc/s6-overlay/user-bundles.d/laravel-queue /etc/s6-overlay/user-bundles.d/laravel-queue
COPY --chown=www-data:www-data ./etc/s6-overlay/user-bundles.d/laravel-scheduler /etc/s6-overlay/user-bundles.d/laravel-scheduler
COPY --chown=www-data:www-data ./etc/s6-overlay/user-bundles.d/user/contents.d /etc/s6-overlay/user-bundles.d/user/contents.d

# Standardport für Nginx und PHP-FPM
EXPOSE 8080