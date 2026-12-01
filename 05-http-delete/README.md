# 5. ¿Cómo ELIMINAR datos? (`http.delete`)

## ¿Qué vamos a aprender?

Aprenderemos a solicitar al servidor la eliminación de un recurso mediante HTTP DELETE.

## 5.1. ¿Para qué sirve DELETE?

`DELETE` solicita eliminar un recurso identificado por una URL. Por ejemplo, eliminar el álbum con identificador 1:

`https://jsonplaceholder.typicode.com/albums/1`

## 5.2. Realizar una petición DELETE

```dart
import 'package:http/http.dart' as http;

Future<void> eliminarAlbum(int id) async {
  final url = Uri.parse(
    'https://jsonplaceholder.typicode.com/albums/$id',
  );

  final response = await http.delete(url);

  if (response.statusCode == 200 ||
      response.statusCode == 204) {
    print('Petición de eliminación completada.');
  } else {
    throw Exception(
      'No se pudo eliminar. Código: ${response.statusCode}',
    );
  }
}
```

El código `204 No Content` indica que la operación se ha realizado correctamente y que no hay cuerpo de respuesta. Por eso no debemos intentar ejecutar `jsonDecode(response.body)` sin comprobar antes si existe contenido.

JSONPlaceholder es un servicio de pruebas: simula la eliminación, pero no modifica de forma permanente su base de datos.

## 5.3. Botón para eliminar

```dart
ElevatedButton(
  onPressed: () async {
    try {
      await eliminarAlbum(1);

      if (!context.mounted) return;

      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('Petición de eliminación completada'),
        ),
      );
    } catch (e) {
      if (!context.mounted) return;

      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error: $e')),
      );
    }
  },
  child: const Text('Eliminar álbum 1'),
);
```

En una aplicación real, antes de eliminar un elemento es recomendable pedir confirmación al usuario.

## 5.4. Errores habituales

- Construir incorrectamente la URL o utilizar un identificador equivocado.
- Suponer que siempre habrá un JSON de respuesta.
- No contemplar los códigos HTTP de error.
- No pedir confirmación antes de una eliminación importante.

## Actividad

Añade un campo para introducir el identificador del álbum que se quiere eliminar. Valida que sea un número entero positivo y realiza la petición DELETE.

## Resumen

`http.delete()` solicita eliminar un recurso. La URL suele incluir el identificador. Debemos comprobar el código de estado y no asumir que el servidor devuelve siempre un cuerpo JSON.

## Referencia oficial

[Flutter Cookbook: Delete data on the internet](https://docs.flutter.dev/cookbook/networking/delete-data)
