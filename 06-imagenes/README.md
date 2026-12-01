# 6. ¿Cómo CARGAR una IMAGEN desde Internet?

## ¿Qué vamos a aprender?

Aprenderemos a mostrar en nuestra interfaz una imagen que está alojada en un servidor remoto.

## 6.1. Image.network()

Flutter dispone del widget `Image.network()`, que recibe una URL y descarga la imagen para mostrarla.

Ejemplo mínimo:

```dart
Image.network(
  'https://picsum.photos/400/250',
)
```

No es necesario descargar manualmente los bytes ni utilizar el paquete `http` para el caso habitual.

## 6.2. Ajustar el tamaño y el encuadre

```dart
Image.network(
  'https://picsum.photos/600/400',
  width: 300,
  height: 200,
  fit: BoxFit.cover,
)
```

`BoxFit.cover` ajusta la imagen al espacio disponible, recortando lo necesario para cubrirlo.

Otros valores habituales son:

- `BoxFit.contain`: muestra la imagen completa dentro del espacio.
- `BoxFit.fill`: estira la imagen para ocupar todo el espacio y puede deformarla.
- `BoxFit.cover`: cubre el espacio, aunque puede recortar parte de la imagen.

## 6.3. Mostrar un indicador mientras carga y gestionar errores

Podemos utilizar `loadingBuilder` para indicar que la imagen se está descargando y `errorBuilder` para mostrar una alternativa si falla.

```dart
Image.network(
  'https://picsum.photos/600/400',
  width: 300,
  height: 200,
  fit: BoxFit.cover,
  loadingBuilder: (context, child, progress) {
    if (progress == null) return child;

    return const SizedBox(
      width: 300,
      height: 200,
      child: Center(
        child: CircularProgressIndicator(),
      ),
    );
  },
  errorBuilder: (context, error, stackTrace) {
    return const SizedBox(
      width: 300,
      height: 200,
      child: Center(
        child: Icon(Icons.broken_image, size: 48),
      ),
    );
  },
)
```

## 6.4. Ejemplo dentro de una tarjeta

```dart
Card(
  clipBehavior: Clip.antiAlias,
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: [
      Image.network(
        'https://picsum.photos/800/400',
        width: double.infinity,
        height: 180,
        fit: BoxFit.cover,
      ),
      const Padding(
        padding: EdgeInsets.all(12),
        child: Text(
          'Imagen descargada desde Internet',
          style: TextStyle(fontSize: 18),
        ),
      ),
    ],
  ),
)
```

## 6.5. Aspectos que debemos tener en cuenta

- La URL debe ser accesible desde el dispositivo.
- Es preferible utilizar HTTPS.
- La descarga puede tardar o fallar.
- Las imágenes grandes consumen memoria y datos.
- En Flutter Web pueden intervenir las restricciones CORS del servidor que aloja la imagen.
- Para listas largas, conviene controlar el tamaño de las imágenes y evitar descargar recursos innecesarios.

## Actividad

Crea una galería con al menos seis imágenes remotas. Utiliza `GridView`, establece el mismo tamaño para todas las imágenes y muestra un icono cuando alguna no se pueda cargar.

## Resumen

`Image.network()` es la forma directa de mostrar imágenes remotas. Podemos controlar tamaño, encuadre, carga y errores mediante sus propiedades.

## Referencia oficial

[Flutter Cookbook: Display images from the internet](https://docs.flutter.dev/cookbook/images/network-image)
