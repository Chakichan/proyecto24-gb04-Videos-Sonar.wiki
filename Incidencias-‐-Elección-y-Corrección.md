# INCIDENCIAS

## Incidencias a corregir.

Las incidencias a corregir serán las siguientes:


### Incidencia 1 

![incidencia1](https://github.com/user-attachments/assets/919cf08e-374a-4491-a050-ec019a5593d0)


Esta incidencia nos indica que el paquete al que pertenece la clase debe ser renombrado ya que no cumple la expresión regular "^[a-z_]+(\.[a-z_][a-z0-9_]*)*$". Por tanto la sentencia en el código "package org.DBAccess;" debe ser corregida. Al tratarse de un paquete incluido en 2 clases distintas, deberá corregirse para ambas para un correcto funcionamiento del microservicio, lo que conllevará la corrección de 2 incidencias.


### Incidencia 2

![incidencia2](https://github.com/user-attachments/assets/9f275bfb-78d4-4d14-aa61-4eb091ef51df)


Esta es la incidencia más recurrente en el análisis, sugiere que se realice una sustitución de la sentencia "System.out" por un Logger. Es la más habitual ya que está presente cada vez que se utiliza "System.out"


### Incidencia 3

![incidencia3](https://github.com/user-attachments/assets/cbb9d2cc-a2e4-4716-a1ac-847d14e5df31)


Para esta incidencia es necesario definir una constante para utilizarla en vez de estar duplicando cada vez el valor de la misma. De esta manera se podría reducir el porcentaje de código duplicado.


### Incidencia 4

![incidencia4](https://github.com/user-attachments/assets/e02d00ef-8ce6-4cae-9c96-a8140e97279d)


La cuarta incidencia a corregir sugiere que se eliminen los bloques comentados que, en este caso contienen código utilizado anteriormente. 


### Incidencia 5

![incidencia5](https://github.com/user-attachments/assets/3b63508f-dfe5-45a8-9a76-bd2a16193a48)


La última incidencia se corresponde con la correción del return type de un método. Se sugiere que se utilice un "return type List" (más genérico) en lugar de un "return type ArrayList" (tipo más específico).





## Corrigiendo las incidencias


A continuación se expone el proceso de corrección de cada una de las incidencias:

### INCIDENCIA 1

Para esta bastará con cambiar el nombre del paquete "org.DBAccess" a "org.dbaccess" para cumplir con la expresión regular nombrada. En este caso el IDE realizará las actualizaciones necesarias en los ficheros para que no exista ningún fallo de compilación.


![Correccion1](https://github.com/user-attachments/assets/d63fb55b-0746-4fb7-9ee7-131cf33d52e3)


### INCIDENCIA 2

Para la corrección de esta situación bastará con definir un "logger" en la clase "VideoAccess" (importando las librerías necesarias) y sustituirlo en el lugar de una instrucción "System.out".

![Correccion2](https://github.com/user-attachments/assets/29446e33-e68f-460c-b91e-1bfa0837eecd)


### INCIDENCIA 3

Esta incidencia se corregirá utilizando una variable global para la clase y utilizar dicha variable al necesitar el separador.


![Correccion3](https://github.com/user-attachments/assets/4d636855-b390-4f20-a296-06b01b0b44b0)


### INCIDENCIA 4

En esta situación se nos pide la utilización de un return type más genérico (caso de List) en lugar de un tipo especificado (caso de Arraylist)

 
![Correccion4](https://github.com/user-attachments/assets/f2d9dffc-1533-467b-a654-801840e66513)


### INCIDENCIA 5

Para la corrección de esta última incidencia, bastará con eliminar las líneas de código comentado.


![Correccion5](https://github.com/user-attachments/assets/951438a8-8449-46df-9bbb-3ec69bb3e048)
