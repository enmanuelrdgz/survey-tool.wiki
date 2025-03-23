Este repositorio contiene el codigo de una API REST construida con Spring Boot. Esta API se ejecuta dentro de un contenedor Docker el cual esta desplegado en una instancia EC2 de AWS. La instancia es una t2.micro (estoy usando la capa gratuita de aws). 

Estoy teniendo problemas para configurar correctamente el servidor, problemas relacionados con la red

En la carpeta controller se encuentran los controladores de la API. He definido 3 controladores:
* AuthController
* PollController
* 