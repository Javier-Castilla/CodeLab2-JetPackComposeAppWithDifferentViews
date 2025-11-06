# Jetpack Compose Basics Codelab

Este proyecto sigue el **Codelab oficial de Android Developers: “Jetpack Compose Basics”**, cuyo objetivo es aprender los fundamentos de **Jetpack Compose**, el toolkit moderno de Android para construir interfaces de usuario de forma declarativa.

## Descripción del ejercicio

Este Codelab guía al desarrollador a través de los conceptos esenciales de **Compose**, entre ellos:

- Creación de funciones **@Composable**.
- Manejo del **estado** con `remember` y `mutableStateOf`.
- Uso de estructuras condicionales dentro de composables (`if`/`else`).
- Organización de la interfaz con **layouts** (`Column`, `Row`, `Surface`).
- Uso de **temas** y del sistema de **Material Design 3**.
- Construcción de **pantallas dinámicas** que reaccionan a cambios de estado.

## Funcionamiento de la aplicación

La aplicación comienza mostrando una **pantalla de bienvenida** con el texto:

> "Welcome to the Basics Codelab!"

y un botón:

> "Continue"

Cuando el usuario pulsa el botón, la pantalla cambia a una **lista de saludos**, en la que cada elemento muestra:

> Hello  
> [Nombre]

Cada tarjeta incluye un botón **“Show more / Show less”** que permite expandir o contraer el contenido, demostrando el comportamiento reactivo de Compose: la interfaz se actualiza automáticamente cuando cambia el estado.

## Aspectos clave aprendidos

- Cómo usar `remember` y `mutableStateOf` para mantener y actualizar el estado en composables.
- Cómo manejar múltiples pantallas dentro de una sola actividad mediante el control del estado (`shouldShowOnboarding`).
- La forma de aplicar **modificadores** (`Modifier.padding`, `Modifier.fillMaxWidth`, etc.) para definir la disposición y estilo de los elementos.
- La creación de interfaces **reactivas y componibles**, donde la interfaz depende directamente del estado.
- El uso de **@Preview** para visualizar diferentes pantallas y configuraciones desde Android Studio sin necesidad de ejecutar la app.

## Tecnologías y herramientas utilizadas

- **Kotlin**
- **Jetpack Compose**
- **Material Design 3 (Material3)**
- **Android Studio**
- **Gradle**

## Cómo ejecutar el proyecto

1. Clonar o descargar este repositorio.
2. Abrirlo con **Android Studio (versión Flamingo o superior)**.
3. Ejecutar la aplicación en un emulador o dispositivo físico.
4. Interactuar con la app siguiendo las instrucciones del Codelab:
    - Pulsa “Continue” en la pantalla de bienvenida.
    - Explora la lista de saludos y prueba los botones “Show more” y “Show less”.

## Autor de la implementación

**Javier Castilla Moreno**
Universidad de Las Palmas de Gran Canaria (ULPGC)
Curso: Programación de Aplicaciones Móviles Nativas — Codelab 2 - JetpackCompose
