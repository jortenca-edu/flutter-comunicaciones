# 2. ¿Cómo OBTENER datos? (`http.get`)

## ¿Qué vamos a aprender?

Aprenderemos a solicitar información a un servidor con el método HTTP `GET`, comprobar la respuesta, interpretar el JSON y mostrar los datos en pantalla.

## 2.1. ¿Para qué sirve GET?

`GET` se utiliza para recuperar información. Por ejemplo, consultar los datos de un álbum, obtener una lista de productos o cargar el perfil de un usuario.

Usaremos la API pública de pruebas [JSONPlaceholder](https://jsonplaceholder.typicode.com/). No requiere registro y permite practicar peticiones HTTP.

Dirección del ejemplo:

`https://jsonplaceholder.typicode.com/albums/1`

## 2.2. Realizar la petición

Primero, añade el paquete:

```bash
flutter pub add http
```

Después importa las bibliotecas necesarias:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
```

Una función sencilla para descargar un álbum:

```dart
Future<http.Response> obtenerAlbum() {
  final url = Uri.parse(
    'https://jsonplaceholder.typicode.com/albums/1',
  );

  return http.get(url);
}
```

`Uri.parse()` transforma el texto de la URL en un objeto `Uri`. `http.get()` devuelve un `Future<http.Response>`: el resultado llegará más adelante.

## 2.3. Comprobar el resultado y convertir JSON

Es preferible que nuestra función devuelva un objeto Dart y no una respuesta HTTP sin procesar.

```dart
class Album {
  final int userId;
  final int id;
  final String title;

  const Album({
    required this.userId,
    required this.id,
    required this.title,
  });

  factory Album.fromJson(Map<String, dynamic> json) {
    return Album(
      userId: json['userId'] as int,
      id: json['id'] as int,
      title: json['title'] as String,
    );
  }
}

Future<Album> obtenerAlbum() async {
  final url = Uri.parse(
    'https://jsonplaceholder.typicode.com/albums/1',
  );

  final response = await http.get(
    url,
    headers: {'Accept': 'application/json'},
  );

  if (response.statusCode == 200) {
    final json = jsonDecode(response.body) as Map<String, dynamic>;
    return Album.fromJson(json);
  }

  throw Exception(
    'No se pudo cargar el álbum. Código: ${response.statusCode}',
  );
}
```

Observa los pasos:

1. Se construye la URL.
2. Se ejecuta `http.get()` y se espera con `await`.
3. Se comprueba el código HTTP.
4. Se convierte `response.body` de texto JSON a un mapa Dart.
5. Se crea un objeto `Album`.
6. Si el servidor devuelve un código inesperado, lanzamos una excepción.

## 2.4. Mostrar los datos con FutureBuilder

`FutureBuilder` permite construir la interfaz según el estado de una operación asíncrona: esperando, resultado disponible o error.

Ejemplo de pantalla:

```dart
import 'package:flutter/material.dart';

class AlbumPage extends StatefulWidget {
  const AlbumPage({super.key});

  @override
  State<AlbumPage> createState() => _AlbumPageState();
}

class _AlbumPageState extends State<AlbumPage> {
  late Future<Album> futureAlbum;

  @override
  void initState() {
    super.initState();
    futureAlbum = obtenerAlbum();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Consultar álbum')),
      body: Center(
        child: FutureBuilder<Album>(
          future: futureAlbum,
          builder: (context, snapshot) {
            if (snapshot.hasData) {
              return Text(
                'Álbum ${snapshot.data!.id}: '
                '${snapshot.data!.title}',
              );
            }

            if (snapshot.hasError) {
              return Text('Error: ${snapshot.error}');
            }

            return const CircularProgressIndicator();
          },
        ),
      ),
    );
  }
}
```

**Importante:** no llames a `obtenerAlbum()` directamente dentro de `build()`. Flutter puede ejecutar `build()` muchas veces y acabarías repitiendo la petición. Por eso guardamos el `Future` en `initState()`.

## 2.5. Errores habituales

- Olvidar `await` al esperar una operación asíncrona.
- No comprobar `statusCode`.
- Intentar convertir a mapa una respuesta que realmente es una lista JSON.
- Suponer que siempre hay conexión a Internet.
- Ejecutar la petición dentro de `build()`.

## Actividad

Modifica el ejemplo para consultar:

`https://jsonplaceholder.typicode.com/albums/2`

Muestra el identificador y el título del álbum. Después prueba una dirección inexistente y comprueba qué error aparece.

## Resumen

`http.get()` permite solicitar datos. La respuesta contiene un código de estado y un cuerpo. Habitualmente convertiremos el JSON recibido en objetos Dart y utilizaremos `FutureBuilder` para representar los estados de carga, éxito y error.

## Referencia oficial

[Flutter Cookbook: Fetch data from the internet](https://docs.flutter.dev/cookbook/networking/fetch-data)
