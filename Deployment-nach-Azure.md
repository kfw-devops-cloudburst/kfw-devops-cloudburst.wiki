To push the mongo:5 docker image into our own container registry, we used the commands
```bash
docker pull mongo:5
docker tag mongo cloudburstacr.azurecr.io/mongo
docker push cloudburstacr.azurecr.io/mongo
```