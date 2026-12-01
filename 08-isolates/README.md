# 8. ¿Cómo procesar documentos grandes en BACKGROUND con Isolates?

## ¿Qué vamos a aprender?

Aprenderemos por qué una operación de cálculo costosa puede bloquear la interfaz y cómo ejecutar el procesamiento de JSON en un isolate independiente.

## 8.1. El problema: una interfaz que deja de responder

En Flutter, el código de la interfaz se ejecuta normalmente en el isolate principal (*main isolate*). Este isolate procesa eventos, reconstruye widgets y participa en la ejecución de animaciones.

En una pantalla que funciona a 60 imágenes por segundo, cada fotograma dispone de aproximadamente:

\[
\frac{1000\text{ ms}}{60} \approx 16,67\text{ ms}
\]

Si ejecutamos en el isolate principal un cálculo síncrono que tarda mucho más que ese presupuesto, el siguiente fotograma puede retrasarse. El usuario percibirá saltos, congelaciones o una interfaz poco fluida (*jank*).

Ejemplos de operaciones costosas:

- Decodificar un JSON enorme.
- Procesar miles de registros.
- Aplicar algoritmos complejos a una colección grande.
- Comprimir o transformar imágenes.

**Importante:** no toda operación asíncrona necesita un isolate. Una petición HTTP normalmente espera por entrada/salida y se gestiona con `Future` y `await`. Un isolate es útil cuando tenemos trabajo de CPU que bloquea el isolate principal.

## 8.2. ¿Qué es un isolate?

Dart utiliza isolates para ejecutar trabajo concurrentemente. Cada isolate tiene su propia memoria y su propio bucle de eventos; no comparte directamente las variables con otros isolates. Se comunican mediante mensajes.

En Flutter podemos utilizar `compute()` para ejecutar una función costosa en un isolate separado en plataformas nativas.

## 8.3. Ejemplo: descargar y procesar un JSON grande

Utilizaremos el endpoint de fotos de JSONPlaceholder, que devuelve una lista extensa de elementos.

Añade las dependencias:

```bash
flutter pub add http
```

Importa:

```dart
import 'dart:convert';
import 'package:flutter/foundation.dart';
import 'package:http/http.dart' as http;
```

Define un modelo:

```dart
class Foto {
  final int id;
  final String title;
  final String url;

  const Foto({
    required this.id,
    required this.title,
    required this.url,
  });

  factory Foto.fromJson(Map<String, dynamic> json) {
    return Foto(
      id: json['id'] as int,
      title: json['title'] as String,
      url: json['url'] as String,
    );
  }
}
```

Crea una función de procesamiento. Esta función recibe un texto JSON y devuelve una lista de objetos `Foto`:

```dart
List<Foto> parsearFotos(String respuestaJson) {
  final datos = jsonDecode(respuestaJson) as List<dynamic>;

  return datos
      .map((elemento) =>
          Foto.fromJson(elemento as Map<String, dynamic>))
      .toList();
}
```

Ahora descarga los datos y procesa el JSON:

```dart
Future<List<Foto>> obtenerFotos() async {
  final url = Uri.parse(
    'https://jsonplaceholder.typicode.com/photos',
  );

  final response = await http.get(url);

  if (response.statusCode != 200) {
    throw Exception(
      'Error descargando fotos: ${response.statusCode}',
    );
  }

  // El parseo se ejecuta en otro isolate.
  return compute(parsearFotos, response.body);
}
```

Fíjate en la diferencia:

```dart
// Procesamiento síncrono en el isolate actual:
final fotos = parsearFotos(response.body);

// Procesamiento en un isolate separado:
final fotos = await compute(parsearFotos, response.body);
```

En el segundo caso, `compute()` ejecuta la función en un isolate de trabajo y devuelve el resultado mediante un `Future`.

## 8.4. ¿Por qué pasamos el texto y no http.Response?

Los isolates tienen memoria independiente y se comunican mediante mensajes. Es preferible enviar datos sencillos y transferibles, como un `String`, en lugar de pasar objetos complejos que contienen recursos internos.

Por eso enviamos `response.body` y realizamos el `jsonDecode` dentro de `parsearFotos`.

La función que se ejecuta con `compute` debe poder ejecutarse de forma independiente: no debe depender de variables de estado de un widget ni de objetos de interfaz.

## 8.5. Mostrar los resultados

Una pantalla puede utilizar `FutureBuilder` para esperar la descarga y el procesamiento:

```dart
class FotosPage extends StatefulWidget {
  const FotosPage({super.key});

  @override
  State<FotosPage> createState() => _FotosPageState();
}

class _FotosPageState extends State<FotosPage> {
  late Future<List<Foto>> futureFotos;

  @override
  void initState() {
    super.initState();
    futureFotos = obtenerFotos();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Fotos')),
      body: FutureBuilder<List<Foto>>(
        future: futureFotos,
        builder: (context, snapshot) {
          if (snapshot.hasError) {
            return Center(
              child: Text('Error: ${snapshot.error}'),
            );
          }

          if (!snapshot.hasData) {
            return const Center(
              child: CircularProgressIndicator(),
            );
          }

          final fotos = snapshot.data!;

          return ListView.builder(
            itemCount: fotos.length,
            itemBuilder: (context, index) {
              final foto = fotos[index];

              return ListTile(
                leading: CircleAvatar(
                  child: Text('${foto.id}'),
                ),
                title: Text(foto.title),
              );
            },
          );
        },
      ),
    );
  }
}
```

## 8.6. ¿Cuándo utilizar compute() y cuándo Isolate.run()?

- `compute()` es una opción sencilla en Flutter para ejecutar una función de cálculo en segundo plano.
- `Isolate.run()` permite ejecutar una computación en un isolate y recuperar su resultado.
- `Isolate.spawn()` permite crear un isolate de larga duración que puede recibir y enviar varios mensajes.

No crees isolates para tareas triviales: iniciarlos y transferir datos también tiene un coste.

**Nota sobre Flutter Web:** el comportamiento de isolates es distinto en web; la API `compute` no implica necesariamente un hilo paralelo como en Android o iOS. Consulta la documentación de concurrencia de Dart para las limitaciones de cada plataforma.

## 8.7. Errores habituales

- Pensar que `async` convierte automáticamente un cálculo de CPU en trabajo paralelo.
- Ejecutar `jsonDecode` de un documento enorme directamente en el isolate principal.
- Intentar acceder desde el isolate de trabajo al estado de un widget.
- Pasar objetos no transferibles.
- Crear isolates para operaciones demasiado pequeñas.
- Olvidar que la descarga HTTP y el parseo JSON son dos trabajos diferentes: la primera es entrada/salida; el segundo puede consumir CPU.

## Actividad

Descarga la lista de fotos de JSONPlaceholder. Compara el tiempo de respuesta percibido al procesar el JSON directamente y al utilizar `compute()`. Para observar mejor la diferencia, prueba con un JSON grande y mide los tiempos con `Stopwatch`.

## Resumen

Cuando un cálculo de CPU bloquea el isolate principal durante más de lo que permite el presupuesto de un fotograma, la interfaz puede perder fluidez. `compute()` permite mover el procesamiento a un isolate de trabajo en plataformas nativas, manteniendo la interfaz más receptiva.

## Referencias oficiales

- [Flutter Cookbook: Parse JSON in the background](https://docs.flutter.dev/cookbook/networking/background-parsing)
- [Dart: Isolates](https://dart.dev/language/isolates)
- [Dart: Concurrency](https://dart.dev/language/concurrency)
