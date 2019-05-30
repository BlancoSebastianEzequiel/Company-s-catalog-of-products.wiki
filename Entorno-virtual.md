Instalar Python 3.6.6 : ```pyenv install 3.6.6 ```

Configurar un entorno virtual para el proyecto: ```pyenv virtualenv 3.6.6 company-s-catalog-of-products```

Crear un archivo ```.python-version``` en el root del directorio del proyecto y escribir en la primera linea del archivo ```company-s-catalog-of-products``` para que el entorno se active automáticamente.

## Pycharm - Configurar instalación de dependencias
Para que las dependencias instaladas en nuestro entorno virtual sean reflejadas en nuestra ide de pycharm debemos:  
* Entrar a ```settings -> Project: Company-s-catalog-of-products -> Project interpreter```.  
* Luego tocar ```rueda de herramientas -> add```.  
* Luego seleccionar ```existing enviroment -> interpreter -> /home/sebastian/.pyenv/versions/company-s-catalog-of-products/bin/python/```.

## Instalar dependencias: 
* ```sh scripts/install.sh```

## Tests

Para que los test corrar se deberia mockear la base de datos. Como no se hizo, de debe instalar mongodb. Para eso ver [aqui](https://github.com/BlancoSebastianEzequiel/Company-s-catalog-of-products/wiki/MongoDB)

Para correr los test se debe ejecutar el siguiente comando: ```sh scripts/test.sh```
