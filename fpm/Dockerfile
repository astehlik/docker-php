# syntax=docker/dockerfile:1

ARG PHP_VERSION

FROM ghcr.io/astehlik/docker-php/php-base:${PHP_VERSION}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3008
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists/,sharing=locked \
    apt-get update -y \
    && apt-get install -y --no-install-recommends \
        php${PHP_VERSION}-fpm \
    && phpdismod xdebug \
    && apt-get --purge -y autoremove \
    && ln -s /usr/sbin/php-fpm${PHP_VERSION} /usr/local/sbin/php-fpm

COPY pool.d/docker.conf pool.d/www.conf.template /etc/php/${PHP_VERSION}/fpm/pool.d/

RUN php_lt() { dpkg --compare-versions "$PHP_VERSION" lt "$1"; } \
    && pool_dir=/etc/php/${PHP_VERSION}/fpm/pool.d \
    && if php_lt 7.3; then \
        sed -i '/^log_limit/d' "$pool_dir/docker.conf" \
        && sed -i '/^decorate_workers_output/d' "$pool_dir/www.conf.template"; \
    fi \
    && if php_lt 8.0; then sed -i '/^pm.status_listen/d' "$pool_dir/www.conf.template"; fi

COPY entrypoint.sh /usr/local/bin/docker-php-entrypoint
RUN chmod +x /usr/local/bin/docker-php-entrypoint

ENTRYPOINT ["/usr/local/bin/docker-php-entrypoint"]

CMD ["php-fpm"]
