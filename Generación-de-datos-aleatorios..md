Para la generación de datos completamente aleatorios, se utiliza Fakerjs, una libria hecha en javascript. Estos datos se generan de forma aleatoria uno por uno en tiempo de ejecución, a diferencia de los demás datos que se generan todos antes de ejecutar los escenarios.

Es necesario utiliza especificar la dependcia en cada prueba de la manera:

const { faker } = require('@faker-js/faker');

y la con la clase _faker_ que acabamos de importar podemos usar los siguientes datos aletorios:

(ejemplo datos aletaorios para creación de un miembro)

      const memberName = faker.name.fullName; 
      const memberEmail = faker.internet.email(); 
      const memberNote = faker.lorem.sentence(); 