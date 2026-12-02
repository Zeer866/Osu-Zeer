# Zeer osu! Android

Objetivo: crear un cliente Android personalizado basado en el código fuente de [osu!lazer](https://github.com/ppy/osu), manteniendo la conexión con los servicios oficiales de osu!.

## Requisitos del proyecto

- Juego completo y jugable en Android (no una app complementaria).
- Identidad visual propia: Zeer osu!.
- Controles táctiles y ajustes adaptados a pantallas móviles.
- Perfil de rendimiento configurable para Android.
- Inicio de sesión y servicios oficiales de osu!.
- APK generado desde el código fuente modificado.

## Estado real

Este repositorio está en preparación y todavía no contiene el código fuente de osu!lazer ni una compilación personalizada. No se debe presentar el APK oficial sin cambios como si fuera Zeer osu!.

## Base técnica

El proyecto original incluye el cliente Android en `osu.Android`, usa .NET for Android y requiere el SDK .NET 10 en la versión actual de su rama principal. La solución móvil oficial es `osu.Android.slnf`.

- Código fuente: https://github.com/ppy/osu
- Guía oficial de compilación: https://github.com/ppy/osu#developing-osu
- Licencia del código: MIT. Se deben conservar los avisos y respetar las marcas y recursos originales.

## Plan de adaptación

1. Incorporar el código fuente completo de osu!lazer a este repositorio conservando su historial y avisos.
2. Crear una capa de personalización Zeer para nombre, icono, colores y pantallas.
3. Añadir opciones Android de rendimiento que el usuario pueda activar o desactivar; no imponer ajustes que reduzcan la calidad o estabilidad.
4. Compilar la variante Android Release desde ese código.
5. Probar instalación, inicio, controles táctiles, login y juego antes de publicar el APK.

**No hay un APK Zeer listo todavía.** La compilación solo se publicará cuando sea realmente el cliente modificado y haya pasado las comprobaciones.
