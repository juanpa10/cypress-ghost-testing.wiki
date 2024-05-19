Para la generación de datos dynamic se utilizó una API de Mockaroo la cual tenía como schema una base de datos que retorna diferentes tipo de datos por cada fila. Esta data es halada por cypress dinámicamente cada vez que va a ejecutar los escenarios mediente el consumo del un servicio rest y el JSON generado por Mockaroo queda en memoria durante tiempo de ejecución.

implementación de api con mockaroo:
![image](https://github.com/juanpa10/cypress-ghost-testing/assets/13543543/32bc86ee-bbd2-4a7f-a75f-bf6ce4b6a2a5)
creación servicio de api (Rest) con mockaroo:
https://my.api.mockaroo.com/users.json?key=bc217260
![image](https://github.com/juanpa10/cypress-ghost-testing/assets/13543543/23821713-d1f0-478d-8ba7-9f42e4155402)
Integración del api rest en el código:
![image](https://github.com/juanpa10/cypress-ghost-testing/assets/13543543/974f84ba-281a-4214-84d1-2b5c09a46df2)
