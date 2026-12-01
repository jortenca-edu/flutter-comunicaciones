# 3. ¿Cómo ENVIAR datos? (`http.post`)

## ¿Qué vamos a aprender?

Aprenderemos a enviar información al servidor para crear un recurso nuevo. Como ejemplo, crearemos un álbum en JSONPlaceholder.

## 3.1. ¿Para qué sirve POST?

El método `POST` se utiliza habitualmente para enviar datos al servidor y crear un recurso, por ejemplo, registrar un usuario o añadir un producto.

En una petición POST podemos enviar un cuerpo (*body*) con los datos. Cuando enviamos JSON, indicamos el formato mediante la cabecera `Content-Type`.

## 3.2. Preparar el proyecto

Si todavía no has añadido el paquete:

```bash
flutter pub add http
```

Importa:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
```

## 3.3. Enviar datos con http.post

```dart
Future<void> crearAlbum(String titulo) async {
  final url = Uri.parse(
    'https://jsonplaceholder.typicode.com/albums',
  );

  final response = await http.post(
    url,
    headers: {
      'Content-Type': 'application/json; charset=UTF-8',
      'Accept': 'application/json',
    },
    body: jsonEncode({
      'title': titulo,
      'userId': 1,
    }),
  );

  if (response.statusCode == 201) {
    final resultado =
        jsonDecode(response.body) as Map<String, dynamic>;

    print('Álbum creado con id: ${resultado['id']}');
  } else {
    throw Exception(
      'No se pudo crear el álbum. Código: ${response.statusCode}',
    );
  }
}
```

### ¿Qué hace cada parte?

- `http.post(url, ...)`: realiza una petición POST.
- `headers`: informa al servidor de que enviamos JSON.
- `jsonEncode(...)`: transforma el mapa Dart en texto JSON.
- `body`: contiene los datos que queremos enviar.
- `response.statusCode`: permite comprobar el resultado.

JSONPlaceholder simula la creación y devuelve una respuesta, pero no conserva realmente los cambios como lo haría una API con base de datos.

## 3.4. Ejemplo de interfaz con un formulario sencillo

```dart
import 'package:flutter/material.dart';

class CrearAlbumPage extends StatefulWidget {
  const CrearAlbumPage({super.key});

  @override
  State<CrearAlbumPage> createState() => _CrearAlbumPageState();
}

class _CrearAlbumPageState extends State<CrearAlbumPage> {
  final controller = TextEditingController();
  String mensaje = '';

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }

  Future<void> enviar() async {
    final titulo = controller.text.trim();

    if (titulo.isEmpty) {
      setState(() => mensaje = 'Escribe un título.');
      return;
    }

    setState(() => mensaje = 'Enviando...');

    try {
      await crearAlbum(titulo);
      if (!mounted) return;
      setState(() => mensaje = 'Petición completada.');
    } catch (e) {
      if (!mounted) return;
      setState(() => mensaje = 'Error: $e');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Crear álbum')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            TextField(
              controller: controller,
              decoration: const InputDecoration(
                labelText: 'Título del álbum',
              ),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: enviar,
              child: const Text('Enviar'),
            ),
            Text(mensaje),
          ],
        ),
      ),
    );
  }
}
```

En una aplicación real conviene deshabilitar el botón mientras se envía la petición para evitar envíos duplicados.

## 3.5. Errores habituales

- Enviar un mapa Dart directamente como `body` en lugar de codificarlo con `jsonEncode`.
- Olvidar la cabecera `Content-Type`.
- No validar los campos del formulario.
- No gestionar excepciones de red.
- Dar por hecho que el servidor guarda los datos solo porque devuelve una respuesta.

## Actividad

Crea un formulario que permita introducir `title` y `userId`. Envía ambos campos a JSONPlaceholder y muestra el JSON devuelto por el servidor.

## Resumen

`http.post()` envía información al servidor. Para enviar JSON debemos codificar los datos con `jsonEncode` y especificar `Content-Type: application/json`.

## Referencia oficial

[Flutter Cookbook: Send data to the internet](https://docs.flutter.dev/cookbook/networking/send-data)
