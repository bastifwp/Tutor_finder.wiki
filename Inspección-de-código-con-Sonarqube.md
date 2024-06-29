# Comentario al margen

Se subió el repositorio de github a la plataforma soundcloud.io, al realizar pruebas notamos que no se puede obtener el resúmen del estado anterior, por lo cual no pudimos recuperar el resúmen de issues de la iteración 0,  sin embargo obtuvimos el gráfico de issues entre la iteración 0 y 1:

![image](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/99b0f47c-c371-4191-9991-e33a511c4790)

La issue que se solucionó para pasar a la iteración 1 fue la siguiente (estaba repetida):

![image](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/572ee370-21dd-42f0-9abd-85be99d896d4)

El problema consistía que la constraseña para la base de datos estaba especificada en un comentario del script frontend.py.
Como solución ante la issue anterior se eliminó el comentario.

# Iteración 1
La inspección de código indicó lo siguiente:
![Proyecto_apprende_V1](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/964ceb05-8ee3-44d0-8885-8db169fced22)

## Selección de Issues
De acuerdo con lo entregado por sonar cloud se determinarón issues prioritarias según los requesitos del cliente.

### Issue 1
![image](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/cba170c4-c866-4783-9113-b79bf8e99099)

La issue anterior indica que la key de la api de google está explicitamente en el código y se recomienda cambiarla, asegurarla y eliminarla del código.

Se selecciona lo anterior debido a que el cliente solicita que la plataforma sea segura y sólo accecible por el equipo de apprende, en caso de que alguien externo acceda al código y obtengan la key de la API google se podría obtener información de las busquedas que realiza el equipo, pudiendo incluso contactar al tallerista aunque no pertenezcan al equipo.

Como solución para lo anterior se propone un archivo txt (el cual no se subirá al repositorio) que tenga las claves de las apis.

### Issue 2
![image](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/dc9e4c8b-0af4-43f0-adc4-21ca3530b2dd)

La issue anterior indica que el parámetro de una función no es consistente con los parámetros de los otros, se recomienta cambiar "cls" por "self" o agregar "self" 

Se selecciona lo anterior pues la consistencia ayuda a comprender el código de una maner más sencilla en caso de que el equipo de apprende quiera realizar modificaciones.

Como solución se cambió el parametro "cls" por "self".

# Iteración 2
La re-inspeción resultó en el siguiente resultado:
![Proyecto_apprende_V2](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/fc5e2821-0d10-4d21-bf68-c8a49ca316b2)

Podemos destacar que las issues seleccionadas fueron efectivamente resuletas:
![fixed_issues](https://github.com/bastifwp/Proyecto_Apprende/assets/128760008/0c8f33fe-d671-4ebb-bfe7-88f7e8e8661b)



