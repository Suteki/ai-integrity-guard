# AI Integrity Guard 0.24.2.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · **Español** · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Guía de uso](https://suteki.github.io/ai-integrity-guard/0.24.2.1/es/)** · [README](README.es.md)

AI Integrity Guard registra los cambios que hacen los agentes de programación en tu Mac. Compara el resultado con una instantánea local y recupera solo los archivos que elijas.

## Novedades de 0.24.2.1

- Reproduce un intervalo grabado, añade un marcador a una alerta y compara las versiones disponibles de los archivos. Un nuevo informe resume el periodo.
- Observa varios agentes a la vez, agrupa los procesos por aplicación y mueve la vista general a otra pantalla. Las nuevas paletas, los patrones y los ajustes de contraste facilitan la lectura del mapa.
- Al abrir Guard de nuevo vuelves a la ventana existente. Puedes cancelar la actualización del historial y revisar las grabaciones activas antes de salir. Al reconectar Codex se conserva el ajuste de protección automática.

## Seguridad y privacidad

**Pruebas** · 393 superadas · 5 omitidas

**Seguridad y privacidad** · 8/8 · `guard-privacy-0.24.2.1.zip`

## Sigue una sesión

- Conecta Codex, Antigravity, Gemini CLI o Claude Code. Para otros comandos, usa Ejecución protegida.
- En Agent Pulse puedes seguir procesos, herramientas y conexiones. Revisa las habilidades marcadas, la actividad sospechosa, el consumo de tokens y las estimaciones de RTK.
- Pide confirmación antes de una llamada compatible o bloquea un destino. Las reglas cubren los hooks compatibles y el túnel HTTPS gestionado. Esta versión no incluye un filtro de red del sistema.
- Previsualiza la reversión de una o varias sesiones, exporta un informe en PDF o TXT o conecta Veil para supervisar una copia enmascarada.

## Controla una tarea en curso

- Al preparar una instantánea o una reversión verás el paso actual y el tiempo transcurrido. Puedes cancelar o pulsar Esc antes de iniciar la restauración. Una vez iniciada la escritura del registro o la restauración de un archivo, Guard la completa.
- Para iniciar una sesión protegida desde CLI o MCP se necesita un estado inicial completo y aprobación local en 90 segundos. Si el cliente se desconecta, se anula la solicitud pendiente.
- Si dejas de esperar a Time Machine, recuperas el control de Guard. macOS puede continuar el respaldo. Las demás grabaciones siguen activas.

## Prueba la recuperación

Con [Moonpost](examples/moonpost-guard.zip) puedes revisar cinco cambios y deshacer dos. La guía explica también las reglas de destino, las habilidades marcadas y la transferencia desde Veil.

## Idiomas

La interfaz, los avisos, los informes, las guías y las demostraciones de Moonpost están disponibles en los 15 idiomas. Usa los enlaces de la parte superior para cambiar de idioma.

## Instalación

Finaliza las grabaciones y abre el DMG firmado con Developer ID en un Mac con chip de Apple y macOS 14 o posterior. La app muestra 0.24.2.1. Para las actualizaciones automáticas se usa el número de cuatro partes 0.24.2.1. Descarga el archivo de suma de verificación junto al DMG y ejecuta este comando en esa carpeta.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Después de instalar la aplicación, comprueba el espacio libre y la cobertura de las instantáneas. Un registro de actividad por sí solo no permite restaurar archivos.
