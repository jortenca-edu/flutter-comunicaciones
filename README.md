# Flutter: Comunicaciones y acceso a servicios web

Material didáctico para **2.º de Desarrollo de Aplicaciones Multiplataforma (DAM)**  
Módulo: **Programación Multimedia y Dispositivos Móviles**

En este libro aprenderás a comunicar una aplicación Flutter con servicios web mediante HTTP, intercambiar información JSON, mostrar imágenes remotas, autenticar peticiones y procesar datos grandes sin bloquear la interfaz.

## Objetivos

Al finalizar, serás capaz de:

- Explicar qué es una API REST y para qué se utiliza HTTP.
- Realizar peticiones `GET`, `POST`, `PUT` y `DELETE` con el paquete `http`.
- Interpretar respuestas HTTP y convertir JSON en objetos Dart.
- Mostrar imágenes alojadas en Internet.
- Enviar tokens de autenticación en las cabeceras HTTP.
- Utilizar isolates para ejecutar cálculos costosos fuera del isolate principal.

## Antes de empezar

Necesitas Flutter y Dart instalados, un editor (por ejemplo, Visual Studio Code o Android Studio) y conexión a Internet.

En un proyecto Flutter, añade el paquete:

```bash
flutter pub add http
```

Consulta el índice para seguir las unidades en orden.

## Idea fundamental

Una aplicación móvil suele actuar como cliente: envía una petición a un servidor y recibe una respuesta. La comunicación puede fallar; por eso siempre debemos contemplar estados de carga, errores de red y códigos HTTP.

## Fuentes y atribución

Este material es una adaptación didáctica, redactada en castellano y con ejemplos propios, basada en la documentación oficial de Flutter:

- [Networking](https://docs.flutter.dev/data-and-backend/networking)
- [Flutter networking cookbook](https://docs.flutter.dev/cookbook/networking)
- [Documentación del paquete http](https://pub.dev/packages/http)
- [Dart: Isolates](https://dart.dev/language/isolates)

La documentación de Flutter se distribuye, salvo indicación contraria, bajo licencia Creative Commons Atribución 4.0. Los ejemplos de código oficiales tienen sus propias condiciones de licencia. Este libro no sustituye a la documentación oficial: la complementa con explicaciones orientadas al aula.
