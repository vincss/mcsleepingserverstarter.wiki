## vincss/mcsleepingserverstarter inside docker
The dockerversion of this project can be used using the following command:

`docker run -d -p 65400:25565 -p 65401:19132/udp -v /home/minecraftserver:/home/mc --name pnpmc --restart=always jannik44/pnpmc`
replace /home/mc with your target path

after starting the docker container you should join for the forst time, then you can modify the server directory or overwrite things for example the worlds

list of features:
https://hub.docker.com/r/jannik44/pnpmc