Welcome to the docker-compose-ghost wiki!


ghost:
  image: gold/ghost:0.7.9
  command: npm start --production
  restart: always  
  ports: 
   - "2368:2368"
  volumes:
   - /var/containerdata/ghost/blog/:/var/lib/ghost
  environment:
   - GHOST_URL=http://blog.qyseu.tk
   - PROD_FORCE_ADMIN_SSL=true