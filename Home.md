Welcome to the backend-api wiki!

Esta es una API construida con Spring Boot 3. Se ejecuta en un servidor de amazon (EC2) dentro de un contenedor docker. 
Tiene los siguientes endpoints:

POST /auth/signup: recibe un JSON con un nickname y una password, obtiene el usuario de la base de datos y compara que las passwords sean iguales.