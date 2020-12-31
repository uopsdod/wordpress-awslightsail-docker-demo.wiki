
**Solution**: set memory limit 

**Solution**: however, you have to give mysql the minimum memory it needs. (which is about 140M)

#### 1. docker-compose: version '3.7'
#### 2. docker-compose: memory syntax  
services:
   db:
     image: mysql:5.7
     deploy:
       resources:
         limits:  
           memory: 150M
         reservations:
           memory: 140M
#### 3. make docker-compose compatible with version 3: --compatibility 
sudo /usr/local/bin/docker-compose --compatibility up -d

#### 4. check it 
sudo docker stats 
