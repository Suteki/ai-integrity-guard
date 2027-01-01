# AI Integrity Guard 0.23.0.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · **Español** · [Deutsch](NOTES.de.md) · [Guía y demostración](README.es.md)

AI Integrity Guard registra los cambios que hacen los agentes de programación en tu Mac. Compara el resultado con una instantánea local y recupera solo los archivos que elijas.

## Novedades de 0.23.0.1

Abre **Ajustes → Privacidad** para consultar los datos locales y la actividad de red. El modo sin conexión suspende las comprobaciones de red y las descargas de la app. No bloquea a otros agentes. Desactívalo para buscar actualizaciones.

## Seguridad y privacidad

El instalador superó las ocho comprobaciones del desarrollador. En una máquina virtual con macOS 26.6.2 no se observaron paquetes salientes durante las tareas locales de CLI y MCP ni al iniciar sin conexión. Con los ajustes predeterminados la app buscó actualizaciones y el único destino observado coincidió con `api.github.com`. Las pruebas no descifraron TLS ni cubrieron todos los flujos. No constituyen una certificación independiente.

Consulta los resultados conjuntos en `Audit-Summary-0.23.0.1.pdf`. Los informes firmados y el verificador están en `guard-privacy-0.23.0.1.zip`. La guía incluye el comando de verificación.

**Recuperación.** En Guard fallaron una vez la prueba de recuperación de diccionarios de dos agentes tras una interrupción y la del bloqueo de comentarios. Ambas pasaron al repetirlas. Se desconocen las causas. Conserva copias de seguridad independientes.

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

La interfaz, los avisos, los informes y las demostraciones de Moonpost están disponibles en español, inglés, alemán y ucraniano.

## Instalación

Finaliza las grabaciones y abre el DMG firmado con Developer ID en un Mac con chip de Apple y macOS 14 o posterior. La app muestra 0.23.0.1. Para las actualizaciones automáticas se usa el número de cuatro partes 0.23.0.1. Descarga el archivo de suma de verificación junto al DMG y ejecuta este comando en esa carpeta.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.0.1-arm64-DeveloperID.dmg.sha256
```

Después de instalar la aplicación, comprueba el espacio libre y la cobertura de las instantáneas. Un registro de actividad por sí solo no permite restaurar archivos.
