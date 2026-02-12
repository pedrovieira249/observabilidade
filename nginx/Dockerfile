FROM nginx:latest

# Remove logs antigos (se existirem)
RUN rm -f /var/log/nginx/access.log && rm -f /var/log/nginx/error.log

# Copia configuração customizada do nginx
COPY default.conf /etc/nginx/conf.d/default.conf

# Baixa e instala filebeat
RUN curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.13.0-amd64.deb && \
    dpkg -i filebeat-7.13.0-amd64.deb && \
    rm filebeat-7.13.0-amd64.deb

# Copia configuração do filebeat
COPY filebeat.yml /etc/filebeat/filebeat.yml

# Garante que o arquivo de configuração tem permissões corretas
RUN chmod 644 /etc/filebeat/filebeat.yml

# Copia entrypoint script
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]