

### Comando para levantar container
```
docker compose up -d
```

### Comando para tirar container
```
docker compose down -v
```

### Comando para cargar definiciones de 
```
docker exec -it rabbit rabbitmqadmin -u admin -p admin1234 import /etc/rabbitmq/definitions.json
```