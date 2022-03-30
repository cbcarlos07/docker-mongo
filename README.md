# Docker  Mongo

    docker network create your-network --subnet 172.24.24.0/24

Then, at the bottom of docker-compose.yaml, put this:

    networks:
      dfefault:
        external: 
          name: your-network
