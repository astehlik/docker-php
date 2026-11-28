# syntax=docker/dockerfile:1

ARG PHP_VERSION

FROM composer:2 AS composer

FROM composer:2.2 AS composer-lts

FROM ghcr.io/astehlik/docker-php/php-base:${PHP_VERSION}

ARG NODEJS_VERSION=26

COPY --from=composer /usr/bin/composer /usr/bin/composer
COPY --from=composer-lts /usr/bin/composer /usr/local/bin/composer-lts

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3008,SC1091
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists/,sharing=locked \
    curl -sS https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor > /usr/share/keyrings/nodesource.gpg \
    && . /etc/lsb-release \
    && echo "deb [signed-by=/usr/share/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODEJS_VERSION}.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list \
    && apt-get update -y \
    && apt-get install -y --no-install-recommends php${PHP_VERSION}-cli \
    && if dpkg --compare-versions "$PHP_VERSION" ge 7.1; then \
        apt-get install -y --no-install-recommends php${PHP_VERSION}-pcov && phpdismod pcov; \
    fi \
    && apt-get install -y --no-install-recommends \
        git \
        git-lfs \
        jq \
        make \
        mariadb-client \
        nodejs \
        openssh-client \
        parallel \
        patch \
        rsync \
        sudo \
        wget \
        zsh \
    && apt-get --purge -y autoremove

RUN npm install -g npm@latest

# Configure default PHP version
RUN update-alternatives --set php /usr/bin/php${PHP_VERSION}

# Composer >= 2.3 aborts on PHP < 7.2.5
RUN if php -r 'exit(PHP_VERSION_ID < 70205 ? 0 : 1);'; then \
        mv /usr/local/bin/composer-lts /usr/bin/composer; \
    else \
        rm /usr/local/bin/composer-lts; \
    fi

COPY entrypoint.sh /usr/local/bin/docker-php-entrypoint
RUN chmod +x /usr/local/bin/docker-php-entrypoint

RUN groupadd -g 1099 localuser \
    && useradd -u 1099 -g localuser -m localuser -s /bin/bash

ENTRYPOINT ["/usr/local/bin/docker-php-entrypoint"]

CMD ["php","-a"]
