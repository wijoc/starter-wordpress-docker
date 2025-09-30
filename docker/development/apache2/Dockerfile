# httpd base image
FROM httpd:2.4

RUN mkdir -p /var/www/html

# Copy the Apache virtual host configuration file to the container
COPY ./docker/development/apache2/httpd.conf /usr/local/apache2/conf/extra/httpd-o23.conf
# COPY ./docker/development/apache2/httpd.conf /etc/apache2/sites-available/httpd-o23.conf
# COPY ./httpd.conf /usr/local/apache2/conf/extra/httpd-o23.conf

# Enable Apache modules to ensure proper functionality
RUN sed -i \
   # Uncomment the configuration for mod_deflate to enable compression
    -e '/#LoadModule deflate_module/s/^#//g' \
    # Uncomment the configuration for mod_proxy to enable proxying capabilities
    -e '/#LoadModule proxy_module/s/^#//g' \
    # Uncomment the configuration for mod_proxy_fcgi to enable FastCGI proxy module
    -e '/#LoadModule proxy_fcgi_module/s/^#//g' \
    /usr/local/apache2/conf/extra/httpd-o23.conf

# Include the virtual host configuration file in the main Apache configuration
RUN echo "Include /usr/local/apache2/conf/extra/httpd-o23.conf" >> /usr/local/apache2/conf/httpd.conf

# Set the ServerName globally to suppress the warning
RUN echo "ServerName localhost" >> /usr/local/apache2/conf/httpd.conf

# Set permissions for the log directory
RUN chmod -R 775 /var/log/apache2 && chown -R daemon:daemon /var/log/apache2

# Set the entry point to the Apache daemon
CMD ["httpd-foreground"]