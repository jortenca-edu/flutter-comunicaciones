# 1. Introducción a las comunicaciones en Flutter

## ¿Qué vamos a aprender?

En esta unidad veremos cómo una aplicación Flutter puede intercambiar información con un servidor remoto y qué papel desempeñan HTTP, las API REST y JSON.

## 1.1. Cliente y servidor

Imagina una aplicación de una tienda. Cuando el usuario abre el catálogo, la aplicación solicita al servidor la lista de productos. El servidor procesa la petición y devuelve una respuesta.

- **Cliente:** la aplicación Flutter que realiza la petición.
- **Servidor:** el sistema remoto que recibe la petición y proporciona datos o ejecuta una operación.
- **API:** conjunto de reglas y direcciones que permiten que ambos sistemas se comuniquen.

La aplicación no necesita conocer cómo está programado internamente el servidor. Solo necesita conocer la API que ofrece.

## 1.2. ¿Qué es HTTP?

HTTP (*Hypertext Transfer Protocol*) es un protocolo de comunicación basado en peticiones y respuestas. En una petición se especifican, entre otros elementos:

- Un método, que expresa la operación deseada.
- Una URL, que identifica el recurso.
- Cabeceras, con información adicional.
- En algunos métodos, un cuerpo con los datos que enviamos.

Los métodos que utilizaremos son:

| Método | Uso habitual |
|---|---|
| `GET` | Obtener un recurso |
| `POST` | Crear o enviar información |
| `PUT` | Actualizar o reemplazar un recurso |
| `DELETE` | Eliminar un recurso |

El significado exacto depende del contrato de cada API. No todos los servidores implementan los métodos de la misma manera.

## 1.3. ¿Qué es JSON?

JSON (*JavaScript Object Notation*) es un formato de texto muy utilizado para intercambiar datos. Aunque su nombre contiene JavaScript, Dart puede procesarlo directamente con la biblioteca `dart:convert`.

Ejemplo:

```json
{
  "id": 7,
  "nombre": "Teclado",
  "precio": 29.95,
  "disponible": true
}
```

En Dart, un objeto JSON se suele representar como `Map<String, dynamic>` y una colección JSON como `List<dynamic>`.

Para convertir texto JSON a estructuras Dart:

```dart
import 'dart:convert';

final Map<String, dynamic> datos =
    jsonDecode(textoJson) as Map<String, dynamic>;
```

Para convertir una estructura Dart a texto JSON:

```dart
final textoJson = jsonEncode({
  'nombre': 'Teclado',
  'precio': 29.95,
});
```

## 1.4. El paquete http

Flutter recomienda el paquete [`http`](https://pub.dev/packages/http) para realizar peticiones HTTP de forma multiplataforma.

Añádelo desde la terminal, dentro de la carpeta del proyecto:

```bash
flutter pub add http
```

E impórtalo en el archivo Dart:

```dart
import 'package:http/http.dart' as http;
```

Las operaciones de red son asíncronas. Por eso se utilizan `Future` y `async`/`await`: la aplicación puede esperar la respuesta sin detener el hilo de interfaz mientras se realiza la comunicación.

## 1.5. Permisos de Internet en Android

Comprueba que el archivo `android/app/src/main/AndroidManifest.xml` contiene este permiso dentro de la etiqueta `<manifest>` y fuera de `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

En macOS también hay que habilitar el acceso de red en los archivos de *entitlements*. Consulta las notas de plataforma de la documentación oficial.

## 1.6. Códigos de estado HTTP

El servidor responde con un código que informa del resultado. Algunos habituales:

- `200 OK`: operación correcta.
- `201 Created`: recurso creado.
- `204 No Content`: operación correcta sin contenido de respuesta.
- `400 Bad Request`: petición incorrecta.
- `401 Unauthorized`: falta autenticación válida.
- `403 Forbidden`: no se permite el acceso.
- `404 Not Found`: recurso inexistente.
- `500 Internal Server Error`: error interno del servidor.

No debemos asumir que una petición ha funcionado solo porque no se ha producido una excepción. Hay que comprobar `response.statusCode`.

## Resumen

Flutter puede comunicarse con servicios web mediante HTTP. El paquete `http` facilita las peticiones; JSON permite intercambiar datos; y `async`/`await` permite esperar respuestas sin bloquear la interfaz.

## Referencias

- [Flutter: Networking](https://docs.flutter.dev/data-and-backend/networking)
- [Dart: JSON and serialization](https://docs.flutter.dev/data-and-backend/serialization/json)
- [Paquete http](https://pub.dev/packages/http)
