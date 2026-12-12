FROM nginx:1.30.9-trixie@sha256:b179244a74b5b647730df8d34d15de47fc5bcdc670b698b7a4f5599b0fcff5dc

# Синхронизация UID/GID с хостом (www-data = 33:33)
RUN groupmod -g 33 www-data && usermod -u 33 www-data

# Настройка Nginx на использование www-data
RUN sed -i 's/^user[[:space:]]\+nginx;/user www-data;/' /etc/nginx/nginx.conf
