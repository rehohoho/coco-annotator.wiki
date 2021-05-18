Welcome to the coco-annotator wiki!

## Commonly used commands

Development build based on local repo
```
docker-compose -f docker-compose.dev.yml up --build
```

Find docker containers
```
docker-compose ps -a
```

Remove containers by names
```
docker-compose rm <container names>
```

Remove all docker containers
```
docker rm $(sudo docker ps -a -q)
```

Resetting volume
```
docker volume rm cocoannotator_mongodb_data
```