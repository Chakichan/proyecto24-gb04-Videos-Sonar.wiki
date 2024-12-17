# Práctica 4 - Análisis estático de código con SonarCloud

## Introducción

En este repositorio se llevará a cabo una corrección del proyecto gracias a un análisis previo de SonarCloud. 

El proceso comenzará realizando un análisis inicial del fork del microservicio de videos donde se identificarán las principales incidencias del mismo. Se seleccionarán 4 incidencias distintas a solucionar y se procederá a su corrección. Por último, se realizará un nuevo análisis llevado a cabo mediante Github Actions para comprobar que se han ralizado las correcciones correctamente.

## Análisis inicial

El primer análisis se llevó a cabo conectando el repositorio a la cuenta de SonarCloud. Los resultados obtenidos en el primer análisis fueron los siguientes:

![Imagen3](https://github.com/user-attachments/assets/02b11ccc-2e07-4645-8cdc-056193c6234e)

![Imagen2](https://github.com/user-attachments/assets/d0251123-a0f2-460b-be29-fed219b60314)

En estas imágenes se puede apreciar el porcentaje de los distintos lenguajes de código utilizados en el proyecto localizado en el repositorio. Además, se pueden identificar la cantidad y los tipos de incidencias. Las incidencias se clasifican en:

* Seguridad - 2 incidencias abiertas. Estas están relacionadas con el uso de la contraseña para acceder a la Base de Datos en PostgreSQL. Al haber 2 clases "Access" para acceder a la BD, habrá 2 variables contraseña, lo que provocará la aparición de estas incidencias.

* Fiabilidad - ninguna incidencia abierta. Nada para corregir.

* Mantenibilidad - 210 incidencias abiertas. La mayoría están relacionadas con el uso de "System.out.println" para imprimir por pantalla y uso repetido de valores en vez del uso de variables estáticas con el mismo valor.

* Duplicación - un porcentaje del 12.9% de duplicación de código. Un valor aceptable para este proyecto.

## Incidencias a corregir.


