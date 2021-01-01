#### one container + one volume = one ec2 + one EBS

You remember to put one volume for db; however, you forget to put another volume for your WordPress app.

As a consequence, you lost your themes & plugins setting every time you 'docker-compose down' (close the containers)

``version: '3.7'``

``services:``

   ``...... ``

   ``wordpress:``

     ``depends_on:``

       ``- db``

     ``image: wordpress:latest``

     ``volumes:``

       ``- app_data:/var/www/html``

     ``ports:``

       ``- "80:80"``

     ``restart: always``

     ``deploy:``

       ``resources:``

         ``limits:  ``

           ``memory: 100M``

         ``reservations:``

           ``memory: 50M``

     ``environment:``

       ``WORDPRESS_DB_HOST: db:3306``

       ``WORDPRESS_DB_USER: wordpress``

       ``WORDPRESS_DB_PASSWORD: wordpress``

``volumes:``

    ``db_data:``

    ``app_data:``


