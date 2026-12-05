<p align="center">
  <img src="assets/images/logo_oye.png" alt="Oye! Organize Your Expenses" width="360">
</p>

<p align="center"><b>Tu dinero, bajo control. ¡Empieza hoy!</b></p>

# Oye! · App multiplataforma en Flutter (Corte 4)

Aplicación móvil para registrar y organizar **gastos con IVA**, hecha con **Flutter** y el lenguaje
**Dart**. Es la misma app del Corte 3 (Android nativo en Java), construida de nuevo con un framework
**multiplataforma**: un solo código fuente sirve para Android y para iPhone.

Guarda todo en la misma **API REST en la nube** de los cortes anteriores (Spring Boot en Render +
PostgreSQL en Neon) y usa **dos sensores** del celular: la **ubicación**, para llenar el lugar del
gasto, y el **acelerómetro**, para recargar la lista al agitar el celular.

---

## Datos de la entrega

| | |
|---|---|
| Estudiante | Gary José Castaño Molina |
| Código | 7502420050 |
| Correo institucional | gcastanom@unicartagena.edu.co |
| Asignatura | Desarrollo de Apps · Universidad de Cartagena |
| Ejercicio asignado | 6 · Gastos |
| Actividad | Corte 4: framework o tecnología libre · **Flutter (Dart)** |
| APK firmado (release) | [`apk/oye-flutter.apk`](apk/oye-flutter.apk) · [descarga directa](https://github.com/gary-castano-m/oye-flutter/raw/main/apk/oye-flutter.apk) |
| API REST en producción | https://oye-api-j5l4.onrender.com |
| Documentación de la API (Swagger) | https://oye-api-j5l4.onrender.com/swagger-ui/index.html |
| Repositorio del backend | https://github.com/gary-castano-m/users-management-spring-boot-hexagonal-ddd |
| Versión nativa del Corte 3 (para comparar) | https://github.com/gary-castano-m/oye-android |
| Videos de sustentación | [Video 1](https://youtu.be/RA_KIW0zdb8) · [Video 2](https://youtu.be/nzjuhqZE6xg) · [Video 3](https://youtu.be/9NgnSQC3wjY) · [Video 4](https://youtu.be/_Ng2xCqbzG0) ([detalle](#videos-de-sustentación)) |

> La API corre en el plan gratuito de Render. Si lleva un rato sin uso, la primera petición tarda
> hasta un minuto mientras el servidor despierta. La app lo tiene en cuenta: el splash hace esa
> primera petición y todas las peticiones esperan hasta 70 segundos.

---

## Videos de sustentación

| # | Video | Enlace |
|:-:|---|---|
| 1 | De Java a Flutter: ¿qué es Oye!? y por qué Flutter | [https://youtu.be/RA_KIW0zdb8](https://youtu.be/RA_KIW0zdb8) |
| 2 | Introducción a Dart: diferencias con Java y por qué sirve para móviles | [https://youtu.be/nzjuhqZE6xg](https://youtu.be/nzjuhqZE6xg) |
| 3 | La arquitectura, los dos sensores y las pruebas | [https://youtu.be/9NgnSQC3wjY](https://youtu.be/9NgnSQC3wjY) |
| 4 | La app en acción y el Corte 3 frente al Corte 4 | [https://youtu.be/_Ng2xCqbzG0](https://youtu.be/_Ng2xCqbzG0) |

---

## Contenido

1. [Qué hace la app](#1-qué-hace-la-app)
2. [Por qué Flutter](#2-por-qué-flutter)
3. [Introducción a Dart](#3-introducción-a-dart)
4. [Dart frente a Java](#4-dart-frente-a-java)
5. [Corte 3 frente a Corte 4](#5-corte-3-frente-a-corte-4)
6. [Requisitos del enunciado](#6-requisitos-del-enunciado)
7. [Arquitectura](#7-arquitectura)
8. [Pantallas](#8-pantallas)
9. [Los dos sensores](#9-los-dos-sensores)
10. [Endpoints que consume la app](#10-endpoints-que-consume-la-app)
11. [Tecnologías](#11-tecnologías)
12. [Instalar el APK](#12-instalar-el-apk)
13. [Compilar desde el código fuente](#13-compilar-desde-el-código-fuente)
14. [Pruebas automáticas](#14-pruebas-automáticas)
15. [Estructura del proyecto](#15-estructura-del-proyecto)
16. [Historial de desarrollo](#16-historial-de-desarrollo)

---

## 1. Qué hace la app

- **Cuenta:** registro, inicio de sesión con usuario o correo, recuperación de la contraseña por correo
  y edición del perfil propio.
- **Gastos:** registrar, listar, editar y eliminar gastos. Cada gasto tiene fecha, valor sin IVA, lugar
  y descripción; el **IVA del 19 %** y el total los calcula la API. Mientras se escribe el valor, la app
  muestra una vista previa del IVA.
- **Reportes de gastos:** por rango de fechas y por lugar, con la cantidad y los totales.
- **Administración (solo ADMIN):** crear, editar (rol y estado) y eliminar usuarios; reportes de
  usuarios por rol y por nombre.
- **Roles:** `MEMBER` ve solo sus gastos; `REVIEWER` ve todos; `ADMIN` ve y administra todo.

La app del Corte 3 y esta usan **la misma API y la misma base de datos**: un gasto creado en una
aparece en la otra. Además se pueden tener **las dos instaladas a la vez**, porque tienen distinto
identificador de paquete. Para no confundirlas, esta versión tiene su propio ícono, con el fondo en
degradado de azul a verde.

## 2. Por qué Flutter

El Corte 4 pide rehacer la app con un framework o tecnología libre de una lista (React Native,
Flutter, Ionic, Xamarin, Kivy, Cordova, Qt, Godot y otros). Se eligió **Flutter** por estas razones:

| Criterio | Flutter | Por qué importa |
|---|---|---|
| Multiplataforma real | Un código → Android, iOS, web y escritorio | Es la diferencia principal con el Corte 3, que solo sirve en Android |
| Rendimiento | Dart se compila a código de máquina (AOT) y Flutter dibuja con su propio motor (Impeller) | No es una página web dentro de una app, como Ionic o Cordova |
| Lenguaje | Dart: tipado, orientado a objetos y con sintaxis muy parecida a Java | Lo aprendido en el Corte 3 se aprovecha casi todo |
| Productividad | *Hot reload*: un cambio aparece en el celular en ~1 segundo, sin perder el estado | En el Corte 3 cada cambio exigía recompilar e instalar |
| Ecosistema | Paquetes oficiales para HTTP, almacenamiento, ubicación y sensores | Los dos sensores se resuelven con paquetes mantenidos |
| Respaldo | Proyecto de código abierto de Google, con versiones estables frecuentes | Documentación y comunidad grandes |

Las otras opciones se descartaron así: **React Native** era la segunda opción (usa JavaScript, más
lejano a Java); **Ionic y Cordova** son apps web empaquetadas; **Godot, MonoGame y Solar2D** son
motores de videojuegos; **Kivy** empaqueta el APK con Buildozer, que no funciona directamente en Windows; **Swift** exige un Mac y solo
sirve para iPhone; **Weex y Fuse** ya no tienen desarrollo activo.

## 3. Introducción a Dart

**Dart** es un lenguaje de programación creado por Google, de código abierto, **orientado a objetos**
y con **tipado fuerte**. Es el lenguaje con el que se escribe todo en Flutter: la lógica *y* las
pantallas. Sus características principales:

**1. Se parece mucho a Java.** Clases, herencia, interfaces, `final`, genéricos (`List<Gasto>`) y
excepciones (`try / catch`) funcionan casi igual:

```dart
class Gasto {
  final String lugar;
  final double valorTotalConIva;

  const Gasto({required this.lugar, required this.valorTotalConIva});
}
```

**2. *Null safety*: los nulos se controlan al compilar.** Un tipo sin `?` **nunca** puede ser `null`;
si puede serlo, se declara con `?` y el compilador obliga a revisarlo. En Java, un `null` olvidado
solo aparece cuando la app se cierra con `NullPointerException`.

```dart
String nombre = 'Gary';   // nunca será null
String? gastoId;          // puede ser null: gasto nuevo
final esNuevo = gastoId == null;
```

**3. `async` / `await`: código asíncrono que se lee de arriba hacia abajo.** Una petición a la API
no bloquea la pantalla, pero se escribe como si fuera secuencial:

```dart
Future<void> iniciarSesion() async {
  final login = await auth.login(usuario, password);   // espera sin congelar la app
  await SessionService.instance.guardarSesion(login);
  Navegacion.irAlMenu(context);
}
```

**4. Inferencia de tipos.** `var` y `final` deducen el tipo, pero sigue siendo tipado fuerte:
`final total = 11900.0;` es un `double` y no puede recibir un texto.

**5. Parámetros con nombre.** Las llamadas se leen solas y el orden no importa:
`gastos.registrar(fecha: '2026-11-28', valorSinIva: 10000, lugar: 'Cartagena', descripcion: 'Almuerzo')`.

**6. Colecciones expresivas.** Se puede usar `if` y `for` dentro de una lista o un mapa:

```dart
items: [
  for (final r in Etiquetas.roles) DropdownMenuItem(value: r, child: Text(Etiquetas.rol(r))),
],
// En un mapa: la clave solo se envía si el valor no es null
{'username': username, 'role': ?role}
```

**7. Dos formas de compilar.** Durante el desarrollo, Dart usa **JIT** (compilación al vuelo), que
permite el *hot reload*. Para el APK final usa **AOT** (compilación anticipada a código de máquina
ARM), que da el rendimiento de una app nativa.

**8. En Flutter, todo es un *widget*.** Las pantallas no se diseñan en XML: se arman en Dart,
metiendo widgets dentro de otros:

```dart
Column(children: [
  Image.asset('assets/images/logo_oye.png'),
  TextFormField(decoration: InputDecoration(labelText: 'Correo'), validator: Validaciones.email),
  ElevatedButton(onPressed: iniciarSesion, child: Text('Iniciar sesión')),
])
```

## 4. Dart frente a Java

| Tema | Java (Corte 3) | Dart (Corte 4) |
|---|---|---|
| Variable | `String nombre = "Gary";` | `String nombre = 'Gary';` o `final nombre = 'Gary';` |
| Nulos | Cualquier objeto puede ser `null`; el error aparece en ejecución | *Null safety*: `String` nunca es null, `String?` sí, y el compilador lo vigila |
| Texto con variables | `"Total: " + total` | `'Total: $total'` · `'Hola, ${usuario.name}'` |
| Clase de datos | Atributos, constructor y *getters* | `final` + constructor con `required this.campo` |
| Leer JSON | Gson con anotaciones `@SerializedName` | `factory Usuario.fromJson(Map<String, dynamic> json)` |
| Asincronía | `call.enqueue(new Callback<>() { onResponse… onFailure… })` | `final r = await http.get(...);` dentro de `try / catch` |
| Funciones como valor | Lambdas e interfaces funcionales | Funciones de primera clase: `validator: Validaciones.email` |
| Parámetros opcionales | Sobrecarga de métodos | Parámetros con nombre y valores por defecto |
| Interfaz gráfica | XML (`activity_login.xml`) + Java (`findViewById`) | Solo Dart: el árbol de widgets |
| Compilación | Bytecode → ART en el celular | JIT para desarrollar, AOT a código de máquina para el APK |

**El mismo login en los dos lenguajes:**

<table>
<tr><th>Java · Corte 3</th><th>Dart · Corte 4</th></tr>
<tr><td>

```java
authRepository.login(usuario, password,
    new Resultado<LoginResponse>() {
        @Override
        public void onExito(LoginResponse r) {
            sesion.guardar(r);
            Navegacion.irAlMenu(LoginActivity.this);
        }
        @Override
        public void onError(String mensaje) {
            tvEstado.setText(mensaje);
        }
    });
```

</td><td>

```dart
try {
  final r = await _auth.login(usuario, password);
  await SessionService.instance.guardarSesion(r);
  Navegacion.irAlMenu(context);
} on ApiException catch (e) {
  _mostrarEstado(e.mensaje, esError: true);
}
```

</td></tr>
</table>

**¿Por qué Dart es buena opción para el desarrollo móvil?**

- **El *hot reload* (JIT) acelera el diseño de pantallas:** se ajusta un color o un texto y se ve al
  instante, con la app en el mismo punto.
- **El APK final (AOT) es código de máquina:** las animaciones y las listas van fluidas.
- **El *null safety* evita la causa más común de cierres en Java,** el `NullPointerException`.
- **`async` / `await` hace legible lo que en móvil es constante:** esperar a la red, al GPS o a la
  base de datos local sin congelar la pantalla.
- **Un solo lenguaje para la lógica y para la interfaz:** no hay que mantener sincronizados un XML y
  una clase Java por cada pantalla.

## 5. Corte 3 frente a Corte 4

### Cómo se resolvió cada parte

| Parte | Corte 3 · Android nativo (Java) | Corte 4 · Flutter (Dart) |
|---|---|---|
| Plataformas | Solo Android | Android e iOS desde el mismo código (el repo incluye la carpeta `ios/`) |
| Lenguajes | Java + XML | Solo Dart |
| Pantallas | 11 Activities, cada una con su layout XML (14 layouts en total) | Widgets en archivos `.dart` |
| Tema y colores | `colors.xml` + `themes.xml` | `AppColors` + `AppTheme` (Material 3) |
| Peticiones HTTP | Retrofit + OkHttp + Gson | Paquete `http` + `dart:convert` en un solo `ApiClient` |
| Token JWT | `AuthInterceptor` | `ApiClient` agrega `Authorization: Bearer` |
| Errores de la API | `ApiCallback` + interfaz `Resultado<T>` | `ApiException` con `try / catch` |
| Sesión | `SharedPreferences` (`SessionManager`) | Paquete `shared_preferences` (`SessionService`), mismas claves |
| Listas | `RecyclerView` + `Adapter` | `ListView.builder` + widgets `FilaGasto` y `FilaUsuario` |
| Formularios | `TextInputLayout.setError` campo por campo | `Form` + `validator` en cada campo |
| GPS | `FusedLocationProviderClient` + `Geocoder` | Paquetes `geolocator` + `geocoding` |
| Acelerómetro | `SensorManager` + `SensorEventListener` | Paquete `sensors_plus` (un `Stream` de lecturas) |
| Ver un cambio | Recompilar e instalar | *Hot reload* en ~1 segundo |
| Pruebas automáticas | No se escribieron pruebas propias | 18 (modelos, validaciones, formatos, sensores y pantallas) |
| Firma del APK | Asistente *Generate Signed APK* | `key.properties` + `flutter build apk --release` (misma llave) |

### En números

| | Corte 3 | Corte 4 |
|---|---|---|
| Código de la app | 41 archivos Java + 14 layouts XML (≈ 3.900 líneas no vacías) | 37 archivos Dart (≈ 3.200 líneas no vacías) |
| Lenguajes que hay que manejar | 2 | 1 |
| Tiempo para ver un cambio de diseño | Compilar e instalar | ~1 segundo con *hot reload* |

### Ventajas y desventajas

| | Corte 3 · Android nativo | Corte 4 · Flutter |
|---|---|---|
| **Ventajas** | Acceso directo a todo el SDK de Android, sin intermediarios · Herramientas oficiales de Android · Componentes nativos reales del sistema · Documentación y ejemplos abundantes | Un solo código para Android e iOS · *Hot reload* · Un solo lenguaje para lógica e interfaz · Menos código y menos archivos · `async`/`await` más legible que los *callbacks* · *Null safety* · Pruebas de pantallas sin celular ni emulador · Se ve igual en todos los dispositivos |
| **Desventajas** | Solo sirve en Android: para iPhone habría que hacer otra app en Swift · Dos lenguajes por pantalla (Java + XML) · Más código repetitivo (`findViewById`, *adapters*, *callbacks*) · Cada cambio exige recompilar | El APK lleva adentro el motor de Flutter para 4 tipos de procesador (el de este proyecto pesa 54 MB) · Hay que aprender Dart y su ecosistema · El hardware (GPS, sensores) depende de paquetes de terceros · El SDK cambia rápido: muchos tutoriales quedan desactualizados · Sigue siendo necesario configurar Android (manifiesto, Gradle, firma) · La compilación release es más pesada (NDK, CMake) |

### Conclusión

Las dos apps hacen exactamente lo mismo contra el mismo backend. **El nativo gana en acceso directo a
Android y en herramientas oficiales; Flutter gana en productividad y en alcance.** Para una app de gestión como
Oye!, con formularios, listas, reportes y dos sensores comunes, Flutter permitió llegar al mismo
resultado con menos código, un solo lenguaje y con la puerta abierta a iPhone sin reescribir nada. El
nativo sigue siendo la mejor opción cuando una app depende de funciones muy específicas del sistema
operativo.

## 6. Requisitos del enunciado

| Requisito | Cómo se cumple |
|---|---|
| Framework o tecnología libre de la lista | Flutter 3.50 con Dart 3.14 |
| Base de datos en internet | PostgreSQL en Neon, a través de la API en Render ([repositorio](https://github.com/gary-castano-m/users-management-spring-boot-hexagonal-ddd)) |
| CRUD de la tabla Usuario | `UsuariosListaScreen` + `UsuarioFormScreen` (ADMIN) |
| CRUD de la tabla Gastos | `GastosListaScreen` + `GastoFormScreen` |
| 2 reportes parametrizados de Usuario | `ReporteUsuariosScreen`: por rol y por nombre |
| 2 reportes parametrizados de Gastos | `ReporteGastosScreen`: por rango de fechas y por lugar |
| Login | `LoginScreen` con token JWT |
| Recordatorio de clave por email | Diálogo en el login → `POST /api/auth/forgot-password` (correo por Brevo) |
| Sensores (como en el Corte 3) | Ubicación y acelerómetro ([sección 9](#9-los-dos-sensores)) |
| Código fuente, APK y README en GitHub | Este repositorio y [`apk/oye-flutter.apk`](apk/oye-flutter.apk) |

## 7. Arquitectura

Cada pantalla le pide a un servicio; los servicios usan un único `ApiClient`, que agrega el token y
convierte los errores en mensajes en español.

```mermaid
flowchart TB
    subgraph APP["App Flutter (Dart)"]
        UI["screens · pantallas (widgets)"]
        W["widgets · encabezado, filas, mensajes"]
        SRV["services · AuthService, GastoService, UsuarioService"]
        API["ApiClient (paquete http) · token, timeout de 70 s y errores"]
        SES["SessionService (shared_preferences)"]
        SEN["sensors · UbicacionService, DetectorAgitar"]
        UI --> W
        UI --> SRV --> API
        SES -. token .-> API
        SEN -. avisan .-> UI
    end
    API -- "HTTPS + JSON" --> RENDER["API REST · Spring Boot en Render"]
    RENDER -- SQL --> NEON[("PostgreSQL · Neon")]
```

## 8. Pantallas

| Pantalla | Qué hace | En el Corte 3 era |
|---|---|---|
| `SplashScreen` | Logo y lema. Despierta el servidor; si hay sesión guardada, la verifica con `/api/users/me` y entra directo al menú | `SplashActivity` |
| `LoginScreen` | Inicio de sesión con usuario o correo; diálogo para recuperar la contraseña | `LoginActivity` |
| `RegistroScreen` | Registro con validación en el celular; al volver deja el usuario escrito en el login | `RegisterActivity` |
| `MenuScreen` | Saludo y rol; la sección *Administración* solo aparece para ADMIN | `MenuActivity` |
| `GastoFormScreen` | Crear o editar un gasto; fecha con calendario en español; vista previa del IVA; **sensor de ubicación** | `GastoFormActivity` |
| `GastosListaScreen` | Lista de gastos con total; editar o eliminar; **agitar** o deslizar hacia abajo para recargar | `GastosListActivity` |
| `PerfilScreen` | Editar los datos propios; contraseña vacía = no se cambia | `PerfilActivity` |
| `ReporteGastosScreen` | Reporte por rango de fechas o por lugar, con totales | `ReporteGastosActivity` |
| `UsuariosListaScreen` + `UsuarioFormScreen` | CRUD de usuarios (ADMIN) | `UsuariosActivity` + `UsuarioFormActivity` |
| `ReporteUsuariosScreen` | Reporte de usuarios por rol o por nombre | `ReporteUsuariosActivity` |

## 9. Los dos sensores

| Sensor | Clase | Dónde se usa | Cómo funciona |
|---|---|---|---|
| **Ubicación** | `sensors/ubicacion_service.dart` | Formulario de gasto | Con `geolocator` revisa que el GPS esté encendido y pide el permiso en tiempo de ejecución; toma **una** lectura y la convierte en dirección con `geocoding` (en español de Colombia). Si no hay dirección, usa las coordenadas. Llena *Lugar* solo si está vacío; el ícono 📍 lo vuelve a pedir. |
| **Acelerómetro** | `sensors/detector_agitar.dart` | Lista de gastos | Con `sensors_plus` escucha un `Stream` de lecturas x, y, z. Calcula la fuerza total en g; por encima de **2,5 g** se considera un agitón (con 1,5 s de espera entre agitones) y la lista se vuelve a pedir a la API. Se pausa mientras el formulario está abierto y se cancela al salir. |

## 10. Endpoints que consume la app

| Método | Ruta | Uso |
|---|---|---|
| POST | `/api/auth/login` | Iniciar sesión (usuario o correo) |
| POST | `/api/auth/register` | Crear cuenta (rol MEMBER) |
| POST | `/api/auth/forgot-password` | Enviar contraseña temporal por correo |
| GET / PUT | `/api/users/me` | Ver y editar el perfil propio |
| GET / POST | `/api/gastos` | Listar y registrar gastos |
| GET / PUT / DELETE | `/api/gastos/{id}` | Consultar, editar y eliminar un gasto |
| GET | `/api/gastos/reports?desde=&hasta=` · `?lugar=` | Reportes de gastos |
| GET / POST | `/api/users` | Listar y crear usuarios (ADMIN) |
| PUT / DELETE | `/api/users/{id}` | Editar y eliminar usuarios (ADMIN) |
| GET | `/api/users/reports?role=` · `?name=` | Reportes de usuarios |
| GET | `/v3/api-docs` | Despertar el servidor desde el splash |

Todas las rutas, salvo las de `/api/auth` y `/v3/api-docs`, llevan el encabezado
`Authorization: Bearer <token>`.

## 11. Tecnologías

| Tecnología | Versión | Para qué |
|---|---|---|
| Flutter | 3.50.1 (stable) | Framework multiplataforma |
| Dart | 3.14 | Lenguaje |
| material_ui | 1.11.1 | Componentes Material 3 (en las versiones recientes de Flutter, Material es un paquete aparte) |
| http | 1.6.0 | Peticiones a la API |
| shared_preferences | 2.5.6 | Guardar la sesión en el celular |
| geolocator | 14.1.2 | Sensor de ubicación (GPS y permisos) |
| geocoding | 5.0.1 | Convertir coordenadas en dirección |
| sensors_plus | 7.1.1 | Acelerómetro |
| flutter_test | SDK | Pruebas automáticas |
| Fuente Poppins Bold | — | Títulos y lema de la marca |

Versión mínima de Android: **7.0 (API 24)**, la que define Flutter 3.50.1 (`flutter.minSdkVersion`).

## 12. Instalar el APK

1. Descarga [`apk/oye-flutter.apk`](apk/oye-flutter.apk) en el celular. En GitHub: abre el archivo y
   toca **Download raw file**.
2. Ábrelo. Si Android lo pide, permite **instalar aplicaciones de origen desconocido** para el
   navegador o el gestor de archivos.
3. Abre **Oye!** (el ícono con fondo azul-verde): el splash despierta el servidor y luego aparece el
   login.
4. Crea una cuenta con **Crear una cuenta**, o entra con un usuario existente.
5. Para el sensor de ubicación, acepta el permiso *Mientras la app está en uso* y ten la ubicación
   encendida.

Si ya tienes instalada la app del Corte 3, no se reemplaza: las dos conviven.

## 13. Compilar desde el código fuente

Requisitos: **Flutter SDK** (canal stable), **Android Studio** con el SDK de Android y conexión a
internet. `flutter doctor` dice si falta algo.

```bash
git clone https://github.com/gary-castano-m/oye-flutter.git
cd oye-flutter
flutter pub get      # descarga los paquetes
flutter test         # corre las pruebas automáticas
flutter run          # instala y abre la app en el celular o emulador conectado
```

Para generar el APK de release:

```bash
flutter build apk --release
```

El APK queda en `build/app/outputs/flutter-apk/app-release.apk`. Se firma con la llave indicada en
`android/key.properties`; ese archivo **no está en el repositorio** (lo ignora Git). Si no existe, el
APK se firma con la llave de depuración. La dirección del backend está en `lib/config/api_config.dart`.

## 14. Pruebas automáticas

`flutter test` corre **18 pruebas** sin celular ni internet:

| Archivo | Qué prueba |
|---|---|
| `test/widget_test.dart` | Conversión del JSON de la API en `Usuario`, `Gasto`, `LoginResponse` y `ReporteGastos` |
| `test/validaciones_test.dart` | Reglas de los formularios: obligatorio, correo, usuario y contraseña |
| `test/login_screen_test.dart` | **Prueba de pantalla:** el login muestra los errores si se envía vacío |
| `test/formato_y_sensores_test.dart` | Formato de dinero (`$ 11.900`) y fechas, y el cálculo de la fuerza del acelerómetro |
| `test/usuarios_test.dart` | El JSON de un usuario omite la contraseña vacía; etiquetas en español |
| `test/reportes_test.dart` | **Prueba de pantalla:** el reporte por lugar exige escribir el lugar |

## 15. Estructura del proyecto

```text
lib/
├── main.dart                  punto de entrada: tema, español y splash
├── config/                    ApiConfig (dirección del backend y tiempo de espera)
├── models/                    Usuario, Gasto, LoginResponse, ReporteGastos (fromJson)
├── services/                  ApiClient, ApiException, SessionService,
│                              AuthService, GastoService, UsuarioService
├── sensors/                   UbicacionService (GPS), DetectorAgitar (acelerómetro)
├── screens/
│   ├── splash_screen.dart
│   ├── auth/  menu/  gastos/  perfil/  usuarios/  reportes/
├── widgets/                   EncabezadoMarca, FilaGasto, FilaUsuario, MensajeEstado, Swoosh
├── theme/                     AppColors, AppTheme
└── utils/                     Validaciones, Formato, Etiquetas, Navegacion
assets/                        logos y fuente Poppins Bold
test/                          18 pruebas automáticas
android/                       proyecto Android: manifiesto, ícono, splash nativo y firma
ios/                           proyecto iOS, con el ícono de la app
apk/oye-flutter.apk            APK listo para instalar
```

## 16. Historial de desarrollo

Cada funcionalidad se hizo en su propia rama y entró a `main` por Pull Request.

| PR | Rama | Qué agregó |
|---|---|---|
| — | `main` | Proyecto base creado con `flutter create` |
| #1 | `feat/base-proyecto` | Modelos, `ApiClient`, sesión, tema de la marca y splash |
| #2 | `feat/autenticacion` | Login, registro, recuperar contraseña y menú por rol |
| #3 | `feat/gastos-sensores` | CRUD de gastos, sensor de ubicación y acelerómetro |
| #4 | `feat/usuarios-perfil` | CRUD de usuarios (ADMIN) y Mi perfil |
| #5 | `feat/reportes` | Los cuatro reportes parametrizados |
| #6 | `feat/identidad-apk` | Ícono, splash nativo, español, firma y APK |
| #7 | `docs/readme` | Este README |
| #8 | `docs/enlace-videos` | Enlaces de los videos de sustentación y descarga directa del APK |

---

Gary José Castaño Molina · Universidad de Cartagena · Ingeniería de Software · 2026
