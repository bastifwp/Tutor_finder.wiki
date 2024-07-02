# Plan de pruebas

Como plan de prueba se realizarán los siguientes test utilizando el software Apache JMeter:
* prueba 1: 10 usuarios consultan al endpoint para crear (POST) una búsqueda
* prueba 2: 10 usuarios consultan al endpoint para modificar (PUT) un taller
* prueba 3: 10 usuarios consultan al endpoint para crear (POST) un tallerista

## Tiempos esperados

De acuerdo con la cantidad de usuarios y la funcionalidad probada hemos determinado los siguientes tiempos de respuesta esperados:
* Prueba 1: Ya que crear una búsqueda implica trabajar con la api de google realizando diversas búsquedas se espera un mayor tiempo esperado que las otras pruebas, en particualar, considerando que son 10 usuarios, estimamos un maximo de 30ms como tiempo de respuesta.

* Prueba 2: Consultar el endopint para modificar un taller no debiera ser costoso, se estima un tiempo de respuesta máximo de 15ms.

* Prueba 3: Luego, crear un tallerista no implica mayor complejidad, se estima un tiempo de respuesta máximo de 15ms. 

De aceurdo con las pruebas anteriores se genraron gráficos guardados en la carpeta loadtests/
