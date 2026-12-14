# NavView Práctica

Práctica de **NavigationView y Fragments** de Aplicaciones Móviles (UTEQ), hecha en Kotlin + XML con Material 3.

Una sola `Activity` (`MainActivity`) con un menú lateral de 7 destinos, `NavHostFragment`, `NavigationUI`, la acción **Clientes → Detalle**, cierre del panel con el botón Atrás e insets del sistema. Cada pantalla tiene solo su icono, título y una breve descripción.

## Capturas

![Inicio](docs/screenshots/01-inicio.png)
![Menú lateral](docs/screenshots/02-menu-lateral.png)
![Clientes](docs/screenshots/03-clientes.png)
![Detalle](docs/screenshots/04-detalle.png)

## Cómo ejecutar

Abre el proyecto en Android Studio y ejecuta `app`, o compila desde la terminal:

```bash
./gradlew :app:assembleDebug
```

## Estructura

- `app/src/main/java/com/example/navview_practica/`: `MainActivity` y un fragment por pantalla.
- `app/src/main/res/layout/`: `activity_main`, `nav_header` y `fragment_*`.
- `app/src/main/res/navigation/nav_graph.xml`: destinos y acción al detalle.
- `app/src/main/res/menu/`: `drawer_menu` (7 opciones) y `toolbar_menu`.
- `app/src/main/res/values/`: colores, textos y tema claro/oscuro.

---

Práctica académica — Irvin Cajas · Ingeniería de Software · UTEQ (2026).
