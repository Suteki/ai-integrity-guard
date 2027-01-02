# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · **Español** · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Guía de uso](https://suteki.github.io/ai-integrity-guard/0.25.0/es/)** · [README](README.es.md)

AI Integrity Guard registra los cambios que hacen los agentes de programación en tu Mac. Compara el resultado con una instantánea local y recupera solo los archivos que elijas.

## Novedades de 0.25.0

- **Configurar agentes** · Guard hará una copia de seguridad de los archivos de configuración existentes antes de modificarlos. Tras actualizar, reinicia el cliente o vuelve a conectar MCP.
- **Pausar supervisión** → **Reanudar supervisión** · Finaliza las tareas protegidas antes de pausar. Los agentes siguen ejecutándose sin supervisión, nuevas instantáneas ni comprobaciones. La supervisión seguirá en pausa tras reiniciar.
- El puerto 443 se suele usar para HTTPS. La dirección y el puerto por sí solos no revelan el propósito exacto.
- En **Todos los grupos**, activa **Solo activos** para ver las ramas activas y sus nodos superiores. Mueve la ventana al monitor que prefieras y abre una tarjeta a pantalla completa. Esc vuelve a la vista anterior. **Minimizar en la barra** mantiene la supervisión. Pulsa un grupo minimizado o elige **Restaurar todo**.
- Abre la tarjeta de RTK o bash para ver el resumen del comando y el nombre de la prueba si está disponible. Los puntos suspensivos ocultan argumentos. Comprueba el PID y el protocolo de la conexión. Una dirección y un puerto coincidentes o una solicitud simultánea al modelo solo dan pistas sobre el motivo del tráfico. Desactiva **Mostrar detalles de la tarea en Agent Pulse** antes de compartir la pantalla.
- Define A y B con marcadores. En **Comparar → Archivos**, pulsa un evento de archivo para ir a él incluso sin instantánea. El recuento de riesgos y el informe siguen el intervalo. Para comparar contenidos necesitas instantáneas. Los filtros no limitan la reversión a los archivos visibles.
- `guard_set_goal` · Actualiza la misma tarjeta en cada paso. Indica su ID de 24 caracteres o un tipo único en el grupo. Reutiliza el ID devuelto. Omite `target` para el propio servidor MCP. El campo opcional `subject` admite hasta 96 caracteres y 240 bytes UTF-8. Omite instrucciones, secretos, rutas y datos personales. La etiqueta dura cinco minutos o hasta enviar `clear` sin asunto.

## Seguridad y privacidad

**Pruebas** · 451 superadas · 5 omitidas

**Seguridad y privacidad** · 8/8 · `guard-privacy-0.25.0.zip`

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

Finaliza las grabaciones y abre el DMG firmado con Developer ID en un Mac con chip de Apple y macOS 14 o posterior. La app muestra 0.25.0. Para las actualizaciones automáticas se usa el número de cuatro partes 0.25.0.0. Descarga el archivo de suma de verificación junto al DMG y ejecuta este comando en esa carpeta.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Después de instalar la aplicación, comprueba el espacio libre y la cobertura de las instantáneas. Un registro de actividad por sí solo no permite restaurar archivos.
