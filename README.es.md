# AI Integrity Guard

[![Versión 0.23.1.1](badges/es/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Pruebas Swift 315 superadas](badges/es/swift.svg)](#seguridad-y-transparencia) [![Omitidas 5](badges/es/skips.svg)](#seguridad-y-transparencia) [![Seguridad y privacidad 8/8](badges/es/checks.svg)](#seguridad-y-transparencia) [![macOS Notarizada](badges/es/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Informes Firmados](badges/es/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip)

[Pruebas del desarrollador e historial de versiones](#seguridad-y-transparencia)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Guía de uso](https://suteki.github.io/ai-integrity-guard/0.23.1.1/es/)** · [Descargar para Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Notas de la versión 0.23.1.1](NOTES.es.md)

**AI Integrity Guard** es una app para macOS que te muestra qué hacen los agentes de programación con IA y te permite deshacer los cambios que no quieres conservar.

Antes de iniciar el agente, Guard puede guardar una instantánea local del proyecto. Durante la sesión puedes ver qué archivos modifica, qué herramientas ejecuta y a qué destinos se conecta. Revisa las diferencias de una o varias sesiones y restaura solo los archivos que elijas.

Guard funciona por sí solo. Combínalo con [Veil](https://github.com/Suteki/veil-releases) para supervisar el trabajo con una copia enmascarada del código.

![De Kiro y cinco agentes a la selección de dos archivos y el registro de la reversión](media/es/moonpost.gif)

*Moonpost, vuelo MP-07. Las pantallas de Guard son reales. Los agentes y el tráfico son ficticios. El ejemplo modifica cinco archivos en disco y revierte dos. Las cifras de CPU, cuotas y tokens son ilustrativas.*

## Instala Guard y comprueba la cobertura

Para cambiar el idioma, abre **Ajustes** y usa el menú del globo terráqueo de la esquina superior derecha.

1. Abre el DMG firmado y notarizado en un Mac con chip de Apple y macOS 14 o posterior. Arrastra **AI Integrity Guard** a Aplicaciones y ábrelo desde allí. Mantén una sola copia activa. Finaliza las grabaciones antes de sustituir la app.
2. Conecta tu cliente en **Ajustes → Protección**. Codex Desktop y CLI, Antigravity, Gemini CLI y Claude Code admiten hooks. Si el cliente te pide que confirmes la confianza en los hooks, revísalos y abre una sesión nueva. Para otra herramienta, usa **Ejecución protegida** e indica su comando.
3. Abre **Comprobación del estado** y ejecuta **Prueba de recuperación** con archivos desechables. Comprueba la carpeta, la reserva de espacio y el estado de la captura. Que un hook esté conectado no garantiza que exista una instantánea.

[Conexión de agentes](media/es/protection.png) · [Historial de sesiones](media/es/history.png) · [Actividad en directo](media/es/activity.png)

## Modo sin conexión

Abre **Ajustes → Privacidad** para consultar los datos locales, las conexiones y la integridad de la app. Activa **Modo sin conexión** para suspender la búsqueda y descarga de actualizaciones, la verificación remota y el envío de comentarios. Puedes seguir verificando la firma local. Guard también suspende las actualizaciones de la lista de amenazas, las consultas de IP y las nuevas conexiones por su túnel gestionado.

Actívalo en cada app por separado. No aísla a otros agentes, navegadores ni servicios del sistema. Desactívalo para volver a recibir actualizaciones.

## Seguridad y transparencia

El desarrollador ejecuta las pruebas de Swift y cuenta las omitidas por separado. Las ocho comprobaciones cubren el análisis de Swift, los secretos en los archivos y en el historial de Git, las vulnerabilidades conocidas de las dependencias, los cambios en llamadas sensibles, el manifiesto de privacidad, el comportamiento aislado de CLI y MCP, la firma y la notarización de Apple.

Estas pruebas del desarrollador solo cubren las compilaciones y los casos indicados. No examinan el contenido cifrado ni descartan transferencias en otros usos. No constituyen una certificación independiente.

| Versión | Compilación | Pruebas Swift · superadas | Omitidas | Seguridad y privacidad | Informes |
|---|---:|---:|---:|---:|---|
| [0.23.1.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) | 83 | 315 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/Audit-Summary-0.23.1.1.pdf) |
| [0.23.0.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.0.1) | 79 | 309 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/guard-privacy-0.23.0.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/Audit-Summary-0.23.0.1.pdf) |
| [0.22.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.22.1.0) | 77 | · | · | · | Sin informe publicado |

El PDF resume las dos apps. El ZIP contiene informes firmados de esta app.

En 0.23.0.1 las cifras de Swift proceden de los registros finales. El PDF reúne ambas apps. El ZIP incluye los informes firmados de las ocho comprobaciones.

### Verificar el instalador

Descarga el DMG y `guard-privacy-0.23.1.1.zip` de la misma versión. Descomprime el ZIP junto al DMG. Incluye informes firmados en PDF y JSON, un inventario de componentes y un verificador independiente de la app. Confirma la huella de la clave pública por otro canal de confianza. En Terminal, abre la carpeta que contiene `verify.py` y ejecuta este comando con Python 3.10 o posterior.

```sh
python3 -B verify.py ../AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg . --trusted-key-sha256 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5
```

## Conserva la ruta y recupera la reserva de combustible

En el ejemplo de Moonpost, un agente mejora la ruta de reparto, pero también reduce la reserva de combustible y deja un archivo de depuración. Conserva la ruta y deshaz los dos cambios no deseados.

[Descarga Moonpost](examples/moonpost-guard.zip) y descomprímelo en una carpeta nueva. No necesitas una cuenta de un proveedor de IA. El README incluido explica el comando de copia.

1. Pulsa **⌘N**, selecciona solo `Moonpost/Before`, elige **Comando personalizado** e introduce esta línea.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Pulsa **Preparar ejecución**. Comprueba la ruta y la instantánea inicial. Pulsa **Ejecutar**. Abre la [sesión](media/es/session.png) y examina las [diferencias](media/es/files.png). Hay 48 paquetes y tres paradas, pero solo queda un 5 % de reserva.
3. Marca únicamente `flight.json` y `debug.trace`. Elige **Previsualizar reversión… → Seguro**. Debe aparecer una sustitución y una eliminación. Si ves otras rutas, cancela.
4. Pulsa **Revertir · 2** y revisa el [registro de la reversión](media/es/result.png). La reserva vuelve al 20 % y el archivo de depuración desaparece. Se conservan la ruta, el mapa y la prueba.

![Vista previa en modo seguro con una sustitución y una eliminación](media/es/rollback.png)

También puedes revisar [los cambios agrupados en Agent Pulse](media/es/batch.png). Para varias ejecuciones, selecciónalas en **Historial de sesiones** y revisa la vista previa conjunta. El modo seguro omite conflictos, lagunas en el historial y cambios de autoría incierta. Comprueba si hay ediciones superpuestas antes de cambiar de política. Crea un punto de restauración antes de trabajar con varios agentes.

## Sigue el trabajo de los agentes

![Kiro, RTK, un anonimizador y cinco ramas en Agent Pulse](media/es/tree.png)

En **Agent Pulse**, abre un nodo para identificar su origen, la actividad observada, el tiempo y los datos disponibles de archivos o red. En la demostración, Kiro delega a través de RTK y un anonimizador en Codex, Antigravity, Claude Code y dos agentes locales llamados Qwen3 y Qwen4. El ejercicio descargable ejecuta un único comando local.

- Compara el [consumo de recursos](media/es/resources.png) por proceso. La vista Cronología muestra las tareas que coincidieron en el tiempo. En Destinos puedes agrupar las conexiones. Oculta las vistas que no uses en Ajustes.
- En [Estadísticas](media/es/statistics.png), filtra el calendario por agente y modelo. El color identifica al más activo y la intensidad refleja la actividad conjunta. Compara los tokens de entrada, en caché y de salida, además de las cuotas comunicadas. El ahorro de RTK es una estimación basada en las mediciones disponibles. Un dato ausente indica que Guard no dispone de esa lectura.
- Revisa la [actividad marcada](media/es/suspicious.png) y las [habilidades](media/es/skills.png). Una descarga que pasa directamente a un intérprete merece una revisión. Comprueba el origen, los archivos y quién invocó la habilidad antes de eliminarla. Una alerta por sí sola no demuestra una intención maliciosa.

## Decide qué solicitudes permitir

![Una solicitud a un subdominio ficticio coincide con la regla del dominio superior](media/es/prompt.png)

En **Seguridad → Agent Firewall**, elige **Protección inteligente**. En **Seguridad → Lista de riesgos**, elige **Preguntar**. Abre la [lista de destinos](media/es/threats.png), añade `orbit.example` y elige la política de consulta para las llamadas compatibles. La regla también cubre `data.orbit.example`. Puedes bloquear la llamada o permitirla una vez, durante la sesión o mediante una regla guardada. Retira las excepciones permanentes cuando dejes de necesitarlas.

- Usa **Supervisión** para observar coincidencias, **Preguntar primero** para revisar destinos desconocidos o **Bloqueo estricto** para exigir permisos explícitos en las solicitudes cubiertas. Delimita el servidor, el puerto, el agente y la duración de cada regla. Importa o exporta listas desde **Archivo**. De una URL se toma solo el nombre del servidor. Revisa la lista opcional de HaGeZi antes de aplicarla o activar su actualización automática.
- Para un comando protegido compatible, activa **Gestionar HTTPS**. El cliente debe admitir un proxy CONNECT con autenticación. [Cerrar conexión](media/es/connection.png) interrumpe un flujo gestionado. Añade una regla de bloqueo para impedir nuevas conexiones cubiertas. La captura muestra un flujo simulado.
- Revisa por separado las [reglas de archivos y carpetas](media/es/access.png). Comprueba el [modo de protección activo](media/es/firewall.png) antes de iniciar el agente.

**Esta versión no incluye un filtro de red del sistema.** Las reglas se aplican a los hooks compatibles y al túnel gestionado. Otros flujos pueden pasar. Mantén activas las protecciones corporativas, la VPN y la gestión del dispositivo.

## Combina Guard con Veil

Prepara una copia enmascarada en Veil, activa la protección de Guard y verifica la sesión en Agent Pulse. [Revisa la transferencia](media/es/handoff.png) para ver los comandos registrados, los intentos de acceder al original y las denegaciones. El ejemplo independiente de Codex registra tres comandos, un intento de acceso al código fuente y una denegación. El recuento depende de las rutas que comunique el cliente. En Veil, revisa los nombres restaurados y guarda la propuesta por separado. Decide qué incluir en el commit de tu repositorio.

## Terminal y MCP

Usa el ejecutable responsable del canal activo. Estos comandos comprueban el registro, el almacenamiento y la recuperación.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

En **Ajustes → Comprobación del estado → Configurar MCP**, elige un cliente MCP y revisa la configuración antes de conectarlo. Reinicia el cliente y solicita `guard_preflight`. Habilita el acceso al flujo de trabajo solo cuando sea necesario. Un inicio protegido requiere una instantánea inicial completa y tu aprobación local en 90 segundos. Desde la vista previa del informe puedes exportarlo en PDF o TXT.

## Prepara la recuperación

En **Puntos de restauración**, guarda el estado de una carpeta antes de una tarea larga. Revisa la retención y el espacio disponible o elige una unidad externa en **Ajustes → Almacenamiento**. Las instantáneas programadas requieren que Guard esté abierto. Time Machine ofrece una vía independiente de recuperación.

Usa **Gestionar datos…** para exportar el historial cifrado. Guarda la clave por separado y verifica el archivo antes de borrar datos. Importa solo archivos de confianza. Para compartir un informe, elige las secciones necesarias en lugar de exportar el historial.

## Límites de la reversión

- Comprueba que aparece **Instantánea lista** en el proyecto correcto. Si falta espacio o algún permiso, o la carpeta no está disponible, podría existir solo un registro de actividad. Mantén una copia de seguridad independiente.
- Una instantánea puede incluir archivos ocultos y credenciales. Protege los archivos exportados y lee los informes antes de compartirlos. Al borrar el historial puedes perder versiones necesarias para recuperar archivos.
- Los cambios de otros procesos en la misma carpeta pueden aparecer en la comparación. Una reversión no retira datos enviados, no anula llamadas a API remotas ni restaura todo el Mac.
- Una conexión puede transportar muchas solicitudes. El tráfico cifrado, los subprocesos y las herramientas que no usan hooks compatibles pueden ser visibles solo en parte. Si el agente no debe acceder al original, usa un sistema invitado aislado.
