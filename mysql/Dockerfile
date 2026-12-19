FROM mysql:8.0
COPY db/* /docker-entrypoint-initdb.d/
ENV MY_SQL_ROOT_PASSWORD=RoboShop@1

# COPY entrypoint.sh /usr/local/bin/entrypoint.sh
# RUN chmod +x /usr/local/bin/entrypoint.sh
# ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]