# 9. Ejercicios prácticos y conclusiones

## Ejercicio 1. Consultar álbumes (GET)

Crea una aplicación que consulte:

`https://jsonplaceholder.typicode.com/albums`

Requisitos:

1. Descarga la lista mediante `http.get`.
2. Convierte el JSON recibido en una lista de objetos Dart.
3. Muestra los álbumes en un `ListView`.
4. Muestra un indicador mientras se descargan los datos.
5. Gestiona los errores de red y los códigos HTTP.

## Ejercicio 2. Crear un álbum (POST)

Crea un formulario con los campos título e identificador de usuario.

Requisitos:

1. Valida que los campos no estén vacíos.
2. Envía los datos mediante `http.post`.
3. Codifica el cuerpo con `jsonEncode`.
4. Muestra el código de respuesta y los datos recibidos.

## Ejercicio 3. Modificar un álbum (PUT)

Permite introducir el identificador de un álbum y un nuevo título. Actualiza el recurso con `http.put` y muestra la respuesta.

## Ejercicio 4. Eliminar un álbum (DELETE)

Permite introducir un identificador. Solicita confirmación antes de enviar `http.delete` y muestra el resultado.

## Ejercicio 5. Galería de imágenes

Crea una galería con `GridView.builder` e `Image.network`.

Requisitos:

- Al menos 12 imágenes.
- Indicador de carga.
- Widget alternativo si falla una imagen.
- Diseño adaptable a distintos tamaños de pantalla.

## Ejercicio 6. Petición autenticada

Utiliza una API de pruebas que proporcione autenticación por token.

Requisitos:

- Obtener un token siguiendo las instrucciones del servicio.
- Enviar `Authorization: Bearer ...`.
- Mostrar un mensaje específico para los errores 401 y 403.
- No guardar ni publicar tokens reales en GitHub.

## Ejercicio 7. Procesamiento en segundo plano

Descarga una lista JSON extensa y conviértela en objetos Dart con `compute()`.

Requisitos:

- Realizar la descarga HTTP.
- Comprobar el código de respuesta.
- Procesar el JSON en un isolate.
- Mostrar el resultado en una lista.
- Comparar el comportamiento con el parseo en el isolate principal.

## Reto final: aplicación CRUD de productos

Desarrolla una aplicación que permita:

- Consultar productos.
- Crear productos.
- Modificar productos.
- Eliminar productos.
- Mostrar imágenes de cada producto.
- Acceder a las operaciones protegidas mediante autenticación.

Se valorará la separación entre interfaz y lógica de acceso a datos, el tratamiento de errores, la claridad del código y la experiencia de usuario.

## Lista de comprobación

- [ ] Sé explicar la diferencia entre GET, POST, PUT y DELETE.
- [ ] Sé utilizar `http` para realizar peticiones.
- [ ] Sé interpretar códigos de estado HTTP.
- [ ] Sé convertir JSON en objetos Dart.
- [ ] Sé mostrar datos asíncronos con `FutureBuilder`.
- [ ] Sé cargar imágenes desde una URL.
- [ ] Sé enviar un token en una cabecera HTTP.
- [ ] Sé explicar por qué un cálculo costoso puede bloquear la interfaz.
- [ ] Sé procesar JSON en un isolate con `compute()`.

## Para seguir aprendiendo

- [Documentación oficial de Flutter: Networking](https://docs.flutter.dev/data-and-backend/networking)
- [Flutter Cookbook: Networking](https://docs.flutter.dev/cookbook/networking)
- [Paquete http en pub.dev](https://pub.dev/packages/http)
- [Dart: Isolates](https://dart.dev/language/isolates)
