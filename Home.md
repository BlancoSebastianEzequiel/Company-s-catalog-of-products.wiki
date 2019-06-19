## Entorno virtual
En caso de querer intalar un entorno virtual ver [aqui](https://github.com/BlancoSebastianEzequiel/Company-s-catalog-of-products/wiki/Entorno-virtual)
## Docker
Si se quiere levantar el proceso dockerizado correr el siguiente comando:  
```sh scripts/build-docker.sh```  

Luego, cada vez que se quiera levantar el docker de nuevo, corremos el siguiente comando:  
```sh scripts/run_docker.sh``` 
 
El primer comando levanta la imagen y el segundo solo levanta el proceso. Si hubiera un cambio en las dependencias a instalar en el archivo ```requirements.txt``` se deberia correr el primer comando

Ver [comandos](https://github.com/BlancoSebastianEzequiel/Company-s-catalog-of-products/wiki/Docker)

## Protocolo de comunicacion del server
Cuando hacemos un request a un endpoint del servidor debemos tener una respuesta de este estilo:
```{'data': some_data, 'ok': True/False}, status```
Donde:
* __data:__ se coloca la informacion que se quiere trasmitir.
* __ok:__ Si es verdadero quiere decir que la consulta fue exitosa. De lo contrario es falso
* __status:__ es el estado http de la consulta

__RECORDAR:__ En caso de éxito para los métodos ```POST``` y ```PATCH```, el status es ```CREATED```. Para el resto, el status de éxito es ```OK```

## Reglas para el nombre del branch

Cada branch tiene que tener el numero del issue al cual corresponde y seguido de
guión medio, el nombre del branch que puede ser el mismo nombre que el issue. Por 
ejemplo: ```1-nombre-del-branch```. Si el branch hace referencia a dos issues,
se puede escribir como: ```1-2-nombre-del-branch```.