## Entorno virtual
En caso de querer intalar un entorno virtual ver [aqui](https://github.com/BlancoSebastianEzequiel/Company-s-catalog-of-products/wiki/Entorno-virtual)
## Docker
Si se quiere levantar el proceso dockerizado correr el siguiente comando:  
```sh scripts/build-docker.sh```  

Luego, cada vez que se quiera levantar el docker de nuevo, corremos el siguiente comando:  
```sh scripts/run_docker.sh``` 
 
El primer comando levanta la imagen y el segundo solo levanta el proceso. Si hubuera un cambio en las dependencias a instalar en el archivo ```requirements.txt``` se deberia correr el primer comando

ver [comandos](https://github.com/BlancoSebastianEzequiel/Company-s-catalog-of-products/wiki/Docker)

## Tests

Para que los test corrar se deberia mockear la base de datos. Como no se hizo, de debe instalar mongodb. Para eso ver [aqui](https://github.com/BlancoSebastianEzequiel/Company-s-catalog-of-products/wiki/MongoDB)

Para correr los test se debe ejecutar el siguiente comando: ```sh scripts/test.sh```