# 4. ¿Cómo ACTUALIZAR datos? (`http.put`)

## ¿Qué vamos a aprender?

Aprenderemos a modificar un recurso que ya existe en el servidor utilizando el método HTTP `PUT`.

## 4.1. ¿Para qué sirve PUT?

`PUT` se utiliza habitualmente para actualizar o reemplazar un recurso identificado por una URL. Por ejemplo, modificar el título del álbum número 1.

La semántica exacta depende de la API. Algunas API utilizan `PATCH` para actualizar solo determinados campos.

## 4.2. Actualizar un álbum

Usaremos JSONPlaceholder:

`https://jsonplaceholder.typicode.com/albums/1`

Código:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<void> actualizarAlbum(String nuevoTitulo) async {
  final url = Uri.parse(
    'https://jsonplaceholder.typicode.com/albums/1',
  );

  final response = await http.put(
    url,
    headers: {
      'Content-Type': 'application/json; charset=UTF-8',
      'Accept': 'application/json',
    },
    body: jsonEncode({
      'id': 1,
      'title': nuevoTitulo,
      'userId': 1,
    }),
  );

  if (response.statusCode == 200) {
    final datos =
        jsonDecode(response.body) as Map<String, dynamic>;

    print('Título actualizado: ${datos['title']}');
  } else {
    throw Exception(
      'Error al actualizar. Código: ${response.statusCode}',
    );
  }
}
```

## 4.3. Diferencia entre POST y PUT

| POST | PUT |
|---|---|
| Habitualmente crea un recurso | Habitualmente actualiza/reemplaza un recurso |
| La URL suele identificar la colección | La URL suele identificar el recurso concreto |
| Ejemplo: `/albums` | Ejemplo: `/albums/1` |

No es una regla absoluta: debemos consultar siempre la documentación de la API.

## 4.4. Actualizar desde un TextField

Podemos reutilizar un `TextField` para recoger el nuevo título:

```dart
final controller = TextEditingController();

TextField(
  controller: controller,
  decoration: const InputDecoration(
    labelText: 'Nuevo título',
  ),
);

ElevatedButton(
  onPressed: () async {
    final titulo = controller.text.trim();

    if (titulo.isEmpty) return;

    try {
      await actualizarAlbum(titulo);
      if (!context.mounted) return;

      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Actualización realizada')),
      );
    } catch (e) {
      if (!context.mounted) return;

      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error: $e')),
      );
    }
  },
  child: const Text('Actualizar'),
);
```

Este fragmento debe colocarse dentro de un método o del `build()` de un widget, y el controlador debe liberarse en `dispose()` cuando corresponda.

## 4.5. Errores habituales

- Utilizar la URL de la colección cuando la API espera el identificador del recurso.
- No enviar los campos que la API exige.
- Confundir `PUT` con `PATCH`.
- No comprobar el código de respuesta.
- Pensar que JSONPlaceholder persiste realmente las modificaciones.

## Actividad

Crea una pantalla que permita introducir el identificador de un álbum y su nuevo título. Realiza una petición PUT y muestra la respuesta.

## Resumen

`http.put()` permite actualizar un recurso. Normalmente se envían los datos en formato JSON y se identifica el recurso mediante la URL.

## Referencia oficial

[Flutter Cookbook: Update data over the internet](https://docs.flutter.dev/cookbook/networking/update-data)
