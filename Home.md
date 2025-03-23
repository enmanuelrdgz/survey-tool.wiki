Este repositorio contiene el codigo de una API REST construida con Spring Boot. Esta API se ejecuta dentro de un contenedor Docker el cual esta desplegado en una instancia EC2 de AWS. La instancia es una t2.micro (estoy usando la capa gratuita de aws). 

Estoy teniendo problemas para configurar correctamente el servidor, problemas relacionados con la red

Los endpoints de la api son los siguientes:

POST auth/signin
Este endpoint recibe las credenciales del usuario (nickname y password), y luego verifica que efectivamente la contrasena es correcta y genera un JWT que se envia al cliente