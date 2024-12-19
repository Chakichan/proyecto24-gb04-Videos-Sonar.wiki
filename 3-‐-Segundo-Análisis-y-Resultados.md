## Integración Continua

Para el segundo análisis, se enviarán los resultados a SonarCloud mediante Integración Continua gracias a Github Actions. Para ello se define en el fichero "main.yml" las instrucciones necesarias para ser analizadas con Sonar (utilizando un SONAR_TOKEN para vincularlo).

El segundo análisis se procesará tras realizar un nuevo commit a la rama main (o rama fix/), donde Github Actions se pondrá en marcha.


![Workflow exitoso](https://github.com/user-attachments/assets/171c199c-3ae8-4849-98cd-cc25be40b066)


Tras visualizar que el workflow ha sido exitoso, se podrá ir a SonarCloud para ver los resultados del análisis.



## Resultados del análisis

![resultados del análisis](https://github.com/user-attachments/assets/bd571e42-4435-45ca-88c7-f4abf4146ec4)

![resultados](https://github.com/user-attachments/assets/71385001-62c9-4302-823d-bba6fc55801c)

El análisis se marca como "failed" ya que no cumple las condiciones de Sonar de Quality Gate. Estas condiciones son las siguientes:

![condicionesGate](https://github.com/user-attachments/assets/f6c93e60-d29b-47d9-b495-0c72916ccb29)

El resumen del nuevo análisis será:


![Resumen general del nuevo analisis](https://github.com/user-attachments/assets/a90c4bbe-80a3-4125-b98c-8b57f6cb92bb)

Además se habrán encontrado 113 incidencias corregidas, aunque habrán aparecido 23 nuevas incidencias. 








## Comparativa de los análisis

La comparativa de los 2 análisis se expondrá a continuación:

Primer análisis:

![Evolución de las issues](https://github.com/user-attachments/assets/cba56e47-f266-4c0e-a8bd-a9acf8fa99ae)

Segundo análisis:

![Evolución de las issues 2](https://github.com/user-attachments/assets/fe6327a3-6a2d-432e-b050-c5e0e133db4f)


## Tareas asignadas

Tras el segundo análisis, se podrá observar que las incidencias corregidas (las cuales estaban asignadas al usuario), ya no aparecerán. Sin embargo, debido a que estas correcciones han podido provocar la aparición de nuevas incidencias, se asignarán automáticamente al usuario el cual las provocó para que sean resueltas por el mismo.

![Creacion de nuevas incidencias](https://github.com/user-attachments/assets/35326a8e-0bfe-47eb-a051-d96c484e45f8)

![nuevas incidencias surgidas a partir de mis correcciones](https://github.com/user-attachments/assets/bc86dc15-3f32-4ad4-91c4-c5c3ab4ba593)







