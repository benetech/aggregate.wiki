1. Install docker: https://docs.docker.com/engine/installation/
2. Install docker-compose:

sudo curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/bin/docker-compose

sudo chmod +x /usr/bin/docker-compose

3. Clone repository: https://github.com/Kharatsa/odkaggregate
4. In repo directory use command: sudo docker-compose up -d
5. ODK Aggregate should be availible on localhost:8080 (port can be changed in docker-compose.yml)
6. If you need to shut down the server use: sudo docker-compose stop
