# Pruebas de Validación de Funcionalidades en Ghost

En esta sección se detallan los escenarios de prueba diseñados para validar las funcionalidades en la aplicación Ghost.

## ES1: Login

### Objetivo
Poder ingresar a la aplicación de Ghost dados las credenciales de usuario

### Pasos de Prueba
1. Ingresar a la aplicación de Ghost.
2. Ingresar el email.
3. Ingresar la contraseña.
4. Dar click en el boton de "Sigin".
5. Se debe poder ver el dashboard de Ghost.

## ES2: Crear Publicación

### Objetivo
Crear un publicación con los datos necesarios y publicarla en la pagina de publicaciones.

### Pasos de Prueba
1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Post".
3. Dar click en "New post".
4. Llenar el título de la publicación.
5. Llenar el contendido de la publicación.
6. Dar click en Publish.

## ES3: Publicar Borrador de Publicación

### Objetivo
Dejar una publicación a la mitad del diligenciamiento y luego volver para publicarla desde la lista de borradores.

### Pasos de Prueba
1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Post".
3. Dar click en "New post".
4. Llenar el título de la publicación.
5. Volver al menu principal (la publicación quedó sin publicarse)
6. Ingresar de nuevo a la pestaña de publicaciones a la sección de borradores "Drafs".
7. Terminar de llenar la información de la publicación.
8. Dar "Publish".

## ES4: Crear Etiqueta

### Objetivo
Crear una etiqueta que se pueda utilizar a lo largo de la aplicación.

### Pasos de Prueba
1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Tags".
3. Dar click en "New tag".
4. Llenar la información de la etiqueta.
5. Guardar la etiqueta "Save".

## ES5: Agregar Tag a Publicación

### Objetivo
Agregar una etiqueta a un publicación de modo que sea más fácil ubicarla por sección.

### Pasos de Prueba
1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Tags".
3. Dar click en "New tag".
4. Llenar la información de la etiqueta.
5. Guardar la etiqueta "Save".
6. Ingresar a la pestaña de publicaciones "Post".
7. Dar click en "New post".
8. Llenar el título de la publicación.
9. Llenar el contendido de la publicación.
10. Ir a la sección de "Settings".
11. Elegir la etiqueta recientemente creada.
12. Dar click en Publish.

## ES6: Crear Página

### Objetivo
Crear una pagina con los datos necesarios y publicarla en la sección de páginas.

### Pasos de Prueba

1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Pages".
3. Dar click en "New page".
4. Llenar el título de la página.
5. Llenar el contendido de la página.
6. Dar click en Publish.

## ES7: Editar Página

### Objetivo
Editar un página ya publicada de modo que se puedan cambiar datos de la misma.

### Pasos de Prueba

1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Pages".
3. Dar click en "New page".
4. Llenar el título de la página.
5. Llenar el contendido de la página.
6. Dar click en Publish.
7. Volver al dashboard.
8. Ingregar a la pestaña de páginas.
9. Ingresar a la opción de la página recientemente creada.
10. Editar la información de la página.
11. Guardar los cambios.

## ES8: Crear Miembro

### Objetivo
Crear un miembro de modo que se pueda pueda agregar a una pagina como subscriptor.

### Pasos de Prueba
1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Members".
3. Dar click en "New member".
4. Llenar el nombre del miembro.
5. Llenar el resto del contendido del miembro.
6. Dar click en Guardar.


## ES9: Editar Miembro

### Objetivo
Editar la información de un miembro ya existente.

### Pasos de Prueba
1. Hacer login en la página.
2. Ingresar a la pestaña de publicaciones "Members".
3. Dar click en "New member".
4. Llenar el nombre del miembro.
5. Llenar el resto del contendido del miembro.
6. Dar click en Guardar.
7. Volver al dashboard.
8. Ingresar a la sección de miembros "Members".
9. Ingresar al miembro recien creado.
10. Editar la información del miembro.
11. Guardar los cambios.

## ES10: Logout

### Objetivo
Poder salir de manera segura de la aplicación.

### Pasos de Prueba
1. Hacer login en la página.
2. Ir al íncono de usuario en la parte inferior izquierda.
   donde se encuentra la imagen de perfil.
3. Dar click en "logout".
4. Confirmar.