# Use the official WordPress image as the base
FROM wordpress:latest

# Set environment variables for database connection
ENV WORDPRESS_DB_HOST=mi_ausbilder_mysql:3306
ENV WORDPRESS_DB_USER=miroot
ENV WORDPRESS_DB_PASSWORD=miroot
ENV WORDPRESS_DB_NAME=mi-ausbilder

# Install necessary dependencies
RUN apt-get update && apt-get install -y \
    default-mysql-client \
    && rm -rf /var/lib/apt/lists/*

# Copy custom wp-config.php file (if needed)
COPY wp-config.php /var/www/html/wp-config.php

# Set correct permissions for WordPress files
RUN chown -R www-data:www-data /var/www/html

# Expose port 80 for WordPress
EXPOSE 80

# Start Apache (included in WordPress image)
CMD ["apache2-foreground"]
