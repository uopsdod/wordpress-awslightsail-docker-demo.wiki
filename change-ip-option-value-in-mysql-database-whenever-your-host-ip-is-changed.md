sudo docker exec -it [container_id] /bin/sh 

mysql -h localhost -u wordpress -p 

use wordpress;

select * from wp_options where option_name in ('siteurl','home');

mysql> UPDATE wp_options SET option_value = 'http://3.36.93.60' WHERE option_name IN ('siteurl','home');