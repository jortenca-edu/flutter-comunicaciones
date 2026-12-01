# 7. ¿Cómo realizar peticiones AUTENTICADAS con Token?

## ¿Qué vamos a aprender?

Aprenderemos a enviar un token de autenticación en una cabecera HTTP para acceder a recursos protegidos por un servidor.

## 7.1. ¿Por qué necesitamos autenticación?

Muchas API no permiten que cualquier persona consulte o modifique todos sus datos. Antes de atender una petición, el servidor puede exigir que el usuario se identifique.

Un mecanismo habitual consiste en que el usuario inicia sesión y el servidor devuelve un token. La aplicación incluye ese token en las peticiones posteriores.

## 7.2. Cabecera Authorization

Una forma muy extendida de enviar un token es utilizar el esquema Bearer:

```text
Authorization: Bearer TU_TOKEN
```

Con el paquete `http`:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<Map<String, dynamic>> obtenerPerfil(String token) async {
  final url = Uri.parse('https://api.ejemplo.com/perfil');

  final response = await http.get(
    url,
    headers: {
      'Accept': 'application/json',
      'Authorization': 'Bearer $token',
    },
  );

  if (response.statusCode == 200) {
    return jsonDecode(response.body) as Map<String, dynamic>;
  }

  if (response.statusCode == 401) {
    throw Exception('Token ausente, caducado o no válido.');
  }

  if (response.statusCode == 403) {
    throw Exception('No tienes permiso para acceder al recurso.');
  }

  throw Exception(
    'Error del servidor: ${response.statusCode}',
  );
}
```

Sustituye `https://api.ejemplo.com/perfil` por la dirección real de la API que utilices en clase. El servidor debe aceptar autenticación Bearer; no todas las API utilizan el mismo mecanismo.

## 7.3. ¿Qué significan 401 y 403?

- `401 Unauthorized`: la petición no tiene credenciales válidas o no se ha autenticado correctamente.
- `403 Forbidden`: el servidor entiende quién eres, pero no te permite realizar esa operación.

La interpretación concreta puede variar según la API.

## 7.4. Buenas prácticas de seguridad

**Nunca publiques un token real en GitHub ni lo incluyas directamente en el código fuente de una aplicación distribuida.**

Un token incluido en una aplicación móvil puede llegar a extraerse del paquete instalado. Las claves privadas y secretos de servidor deben permanecer en un backend seguro.

Recomendaciones:

- No escribas tokens reales en ejemplos, capturas o repositorios públicos.
- Utiliza HTTPS.
- No imprimas tokens en la consola.
- Gestiona la caducidad y renovación según las reglas del servicio.
- Almacena credenciales de usuario con mecanismos de almacenamiento seguro adecuados.
- Para una API propia, valida los tokens en el servidor.

## 7.5. Prueba conceptual

Para probar esta función necesitas una API de demostración que proporcione un token y un endpoint protegido. No inventes un token ni esperes que JSONPlaceholder valide Bearer tokens: ese servicio se utiliza para ejemplos CRUD, no como sistema de autenticación.

## Actividad

Utiliza una API de prácticas que proporcione autenticación. Realiza una petición con un token válido y otra con un token incorrecto. Compara los códigos de respuesta y muestra mensajes adecuados.

## Resumen

Las peticiones autenticadas suelen enviar el token en la cabecera `Authorization`. En el esquema Bearer, el valor comienza por `Bearer `. Los tokens deben tratarse como credenciales y protegerse.

## Referencia oficial

[Flutter Cookbook: Make authenticated requests](https://docs.flutter.dev/cookbook/networking/authenticated-requests)
