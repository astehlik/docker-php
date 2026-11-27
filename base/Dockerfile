# syntax=docker/dockerfile:1

FROM ubuntu:24.04

ARG PHP_VERSION

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8
ENV PHP_VERSION=${PHP_VERSION}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3008,SC1091
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists/,sharing=locked \
    : "${PHP_VERSION:?build-arg PHP_VERSION is required}" \
    # Disable automatic APT cache clearing since we use a cache mount \
    && rm /etc/apt/apt.conf.d/docker-clean \
    && apt-get update \
    && apt-get dist-upgrade -y \
    && apt-get install -y --no-install-recommends ca-certificates curl gnupg \
    && curl -sSLo /tmp/debsuryorg-archive-keyring.deb https://packages.sury.org/debsuryorg-archive-keyring.deb \
    && dpkg -i /tmp/debsuryorg-archive-keyring.deb \
    && rm /tmp/debsuryorg-archive-keyring.deb \
    && . /etc/lsb-release \
    && echo "deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] https://packages.sury.org/php/ $DISTRIB_CODENAME main" > /etc/apt/sources.list.d/php.list \
    && apt-get update -y \
    && php_lt() { dpkg --compare-versions "$PHP_VERSION" lt "$1"; } \
    && extensions=(amqp apcu bcmath curl gd imap intl ldap mbstring mysql pgsql phpdbg redis soap sqlite3 xdebug xml zip) \
    && if ! php_lt 7.0 && php_lt 8.0; then extensions+=(apcu-bc); fi \
    && if php_lt 8.0; then extensions+=(json); fi \
    && if php_lt 8.2; then extensions+=(igbinary mcrypt); fi \
    && apt-get install -y --no-install-recommends "${extensions[@]/#/php${PHP_VERSION}-}" \
    && apt-get install -y --no-install-recommends \
        ghostscript \
        graphicsmagick \
        imagemagick \
        language-pack-en \
        language-pack-de \
        zip \
        unzip \
    && apt-get --purge -y autoremove \
    && phpdismod xdebug
