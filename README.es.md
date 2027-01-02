# AI Integrity Guard

[![Versión 0.25.1](badges/es/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Pruebas 457/457](badges/es/total.svg)](#seguridad-y-transparencia) [![Pruebas aparte 5/5](badges/es/separate.svg)](#seguridad-y-transparencia) [![Seguridad y privacidad 8/8](badges/es/checks.svg)](#seguridad-y-transparencia) [![macOS Notarizada](badges/es/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Informes Firmados](badges/es/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Pruebas del desarrollador e historial de versiones](#seguridad-y-transparencia)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Guía de uso](https://suteki.github.io/ai-integrity-guard/0.25.1/es/)** · [Descargar para Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Notas de la versión 0.25.1](NOTES.es.md)

**AI Integrity Guard** es una app para macOS que te muestra qué hacen los agentes de programación con IA y te permite deshacer los cambios que no quieres conservar.

Antes de iniciar el agente, Guard puede guardar una instantánea local del proyecto. Durante la sesión puedes ver qué archivos modifica, qué herramientas ejecuta y a qué destinos se conecta. Revisa las diferencias de una o varias sesiones y restaura solo los archivos que elijas.

Guard funciona por sí solo. Combínalo con [Veil](https://github.com/Suteki/veil) para supervisar el trabajo con una copia enmascarada del código.

[GateCheck](https://github.com/Suteki/gatecheck) revisa los ajustes de seguridad de macOS, el DNS y los repositorios de Git sin modificar nada.

[Primer inicio](#instala-guard-y-comprueba-la-cobertura) · [Casos prácticos](#trabajo-con-agentes) · [Probar Moonpost](#conserva-la-ruta-y-recupera-la-reserva-de-combustible) · [Veil + Guard](#combina-guard-con-veil) · [CLI / MCP](#terminal-y-mcp)

![De Kiro y cinco agentes a la selección de dos archivos y el registro de la reversión](media/es/moonpost.gif)

*Moonpost, vuelo MP-07. Las pantallas de Guard son reales. Los agentes y el tráfico son ficticios. El ejemplo modifica cinco archivos en disco y revierte dos. Las cifras de CPU, cuotas y tokens son ilustrativas.*

Los datos de Moonpost son ficticios, incluidos los identificadores de sesiones y tarjetas.

## Instala Guard y comprueba la cobertura

Para cambiar el idioma, abre **Ajustes** y usa el menú del globo terráqueo de la esquina superior derecha.

1. Abre el DMG firmado y notarizado en un Mac con chip de Apple y macOS 14 o posterior. Arrastra **AI Integrity Guard** a Aplicaciones y ábrelo desde allí. Mantén una sola copia activa. Finaliza las grabaciones antes de sustituir la app.
2. Conecta tu cliente en **Ajustes → Protección**. Codex Desktop y CLI, Antigravity, Gemini CLI y Claude Code admiten hooks. Si el cliente te pide que confirmes la confianza en los hooks, revísalos y abre una sesión nueva. Para otra herramienta, usa **Ejecución protegida** e indica su comando.
3. Abre **Comprobación del estado** y ejecuta **Prueba de recuperación** con archivos desechables. Comprueba la carpeta, la reserva de espacio y el estado de la captura. Que un hook esté conectado no garantiza que exista una instantánea.

[Conexión de agentes](media/es/protection.png) · [Historial de sesiones](media/es/history.png) · [Actividad en directo](media/es/activity.png)

**Ajustes → Protección → Protección automática de agentes**

En una instalación nueva la casilla viene marcada. Conecta cada cliente por separado. Desmárcala para pausar las instantáneas automáticas y las comprobaciones de direcciones de estos clientes. Guard pide confirmación antes de finalizar las grabaciones activas. Al cerrar la ventana, elige **Mantener en segundo plano** para mantener la protección. Si sales de Guard, ábrelo manualmente para reactivar el inicio automático.

![Instala Guard y comprueba la cobertura](media/es/protection.png)

[Protección automática de agentes](media/es/integrations.png) · [Supervisión](media/es/monitoring.png)

## Trabajo con agentes

**Veo Codex. ¿Podré deshacer el próximo cambio?** Comprueba la [conexión del agente](media/es/protection.png) y abre un chat nuevo en la carpeta del proyecto. Espera a que esté lista la instantánea de esa carpeta. Si falta espacio, aplaza la tarea. Liberarlo después no recupera los originales.

**Dos agentes y yo modificamos el mismo proyecto.** Selecciona las dos ejecuciones en el [historial de sesiones](media/es/history.png). Deja `config.json` sin marcar para conservar tus cambios. Comprueba en la vista previa que solo se revertirán los archivos generados.

**Una habilidad nueva intenta contactar con un dominio desconocido.** Si Guard pide permiso, rechaza la solicitud. Revisa [el origen de la habilidad y quién la invocó](media/es/skills.png). Compara el dominio con el servicio previsto. Una IP compartida no identifica al responsable.

**El consumo de tokens se disparó durante la noche.** Elige el día en [Estadísticas](media/es/statistics.png) y compara agentes y modelos. Si el aumento proviene de la entrada en caché, consulta el importe real en la factura del proveedor.

![Registro de actividad](media/es/suspicious.png)

## Seguridad y transparencia

**0.25.1 · 2027-01-02** · Se superaron las 457 pruebas. Las 5 que se omitieron en la ejecución inicial se superaron por separado. La tabla muestra los resultados originales de los informes firmados.

El desarrollador firma un resumen de las pruebas, las pruebas de carga y las comprobaciones de seguridad y privacidad de este instalador. Las pruebas omitidas se cuentan por separado.

Estas pruebas del desarrollador solo cubren las compilaciones y los casos indicados. No examinan el contenido cifrado ni descartan transferencias en otros usos. No constituyen una certificación independiente.

| Versión | Compilación | Pruebas · superadas | Omitidas | Seguridad y privacidad | Informes |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Modo sin conexión

Abre **Ajustes → Privacidad** para consultar los datos locales, las conexiones y la integridad de la app. Activa **Modo sin conexión** para suspender la búsqueda y descarga de actualizaciones, la verificación remota y el envío de comentarios. Puedes seguir verificando la firma local. Guard también suspende las actualizaciones de la lista de amenazas, las consultas de IP y las nuevas conexiones por su túnel gestionado.

Actívalo en cada app por separado. No aísla a otros agentes, navegadores ni servicios del sistema. Desactívalo para volver a recibir actualizaciones.

![Modo sin conexión](media/es/privacy.png)

### Verificar el instalador

Descarga el DMG y el `guard-privacy-0.25.1.zip` de la misma versión. Descomprime el ZIP en una carpeta vacía y coloca allí el DMG. Confirma la huella de la clave pública por otro canal de confianza. Ejecuta los comandos en esa carpeta desde Terminal. Detente si alguna comprobación falla.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Accesibilidad](media/es/appearance.png)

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

[Ejecución protegida](media/es/launch.png)

## Sigue el trabajo de los agentes

![Kiro, RTK, un anonimizador y cinco ramas en Agent Pulse](media/es/tree.png)

En **Agent Pulse**, abre un nodo para identificar su origen, la actividad observada, el tiempo y los datos disponibles de archivos o red. En la demostración, Kiro delega a través de RTK y un anonimizador en Codex, Antigravity, Claude Code y dos agentes locales llamados Qwen3 y Qwen4. El ejercicio descargable ejecuta un único comando local.

- Compara el [consumo de recursos](media/es/resources.png) por proceso. La vista Cronología muestra las tareas que coincidieron en el tiempo. En Destinos puedes agrupar las conexiones. Oculta las vistas que no uses en Ajustes.
- En [Estadísticas](media/es/statistics.png), filtra el calendario por agente y modelo. El color identifica al más activo y la intensidad refleja la actividad conjunta. Compara los tokens de entrada, en caché y de salida, además de las cuotas comunicadas. El ahorro de RTK es una estimación basada en las mediciones disponibles. Un dato ausente indica que Guard no dispone de esa lectura.
- Revisa la [actividad marcada](media/es/suspicious.png) y las [habilidades](media/es/skills.png). Una descarga que pasa directamente a un intérprete merece una revisión. Comprueba el origen, los archivos y quién invocó la habilidad antes de eliminarla. Una alerta por sí sola no demuestra una intención maliciosa.

En el árbol en directo, elige **Todos los grupos** o **Por aplicación**. Pulsa ⌥⌘L, mueve la vista general a la pantalla deseada y elige **Observar a pantalla completa**. Pulsa Esc para volver.

En una comparación de texto, usa **Solo cambios** y **Mostrar espacios en blanco** para detectar cambios invisibles. En **Apariencia → Accesibilidad** elige un perfil de visión del color o activa las formas y los patrones.

En **Todos los grupos**, activa **Solo activos** para ver las ramas activas y sus nodos superiores. Mueve la ventana al monitor que prefieras y abre una tarjeta a pantalla completa. Esc vuelve a la vista anterior. **Minimizar en la barra** mantiene la supervisión. Pulsa un grupo minimizado o elige **Restaurar todo**.

Abre la tarjeta de RTK o bash para ver el resumen del comando y el nombre de la prueba si está disponible. Los puntos suspensivos ocultan argumentos. Comprueba el PID y el protocolo de la conexión. Una dirección y un puerto coincidentes o una solicitud simultánea al modelo solo dan pistas sobre el motivo del tráfico. Desactiva **Mostrar detalles de la tarea en Agent Pulse** antes de compartir la pantalla.

![Resumen del comando](media/es/command.png)

![Conexión de red](media/es/destination.png)

### Investigar un cambio entre dos eventos

**Agent Pulse → Mapa → Repetición**

Elige un agente o proyecto. Arrastra el cursor hasta un cambio de archivo y cambia de vista para consultar la actividad de red de ese momento. Guarda el evento como marcador. **Pausar en riesgos** detiene la reproducción mientras la grabación continúa.

**Comparar → Instantáneas**

Mantén pulsada Mayús y arrastra para marcar A y B. Compara los eventos o usa **Informe** para exportar los totales en PDF o TXT. En la ventana principal, selecciona sesiones completas y revisa la vista previa de la reversión. Las instantáneas cubren sesiones enteras. Los filtros de eventos no reducen la selección de archivos.

Define A y B con marcadores. En **Comparar → Archivos**, pulsa un evento de archivo para ir a él incluso sin instantánea. El recuento de riesgos y el informe siguen el intervalo. Para comparar contenidos necesitas instantáneas. Los filtros no limitan la reversión a los archivos visibles.

![Repetición](media/es/review.gif)

[Resumen](media/es/replay.png) · [Repetición · Comparar](media/es/interval.png) · [Repetición · Archivos](media/es/interval-files.png) · [Atajos y preferencias](media/es/views.png)

## Decide qué solicitudes permitir

![Una solicitud a un subdominio ficticio coincide con la regla del dominio superior](media/es/prompt.png)

En **Seguridad → Agent Firewall**, elige **Protección inteligente**. En **Seguridad → Lista de riesgos**, elige **Preguntar**. Abre la [lista de destinos](media/es/threats.png), añade `orbit.example` y elige la política de consulta para las llamadas compatibles. La regla también cubre `data.orbit.example`. Puedes bloquear la llamada o permitirla una vez, durante la sesión o mediante una regla guardada. Retira las excepciones permanentes cuando dejes de necesitarlas.

- Usa **Supervisión** para observar coincidencias, **Preguntar primero** para revisar destinos desconocidos o **Bloqueo estricto** para exigir permisos explícitos en las solicitudes cubiertas. Delimita el servidor, el puerto, el agente y la duración de cada regla. Importa o exporta listas desde **Archivo**. De una URL se toma solo el nombre del servidor. Revisa la lista opcional de HaGeZi antes de aplicarla o activar su actualización automática.
- Para un comando protegido compatible, activa **Gestionar HTTPS**. El cliente debe admitir un proxy CONNECT con autenticación. [Cerrar conexión](media/es/connection.png) interrumpe un flujo gestionado. Añade una regla de bloqueo para impedir nuevas conexiones cubiertas. La captura muestra un flujo simulado.
- Revisa por separado las [reglas de archivos y carpetas](media/es/access.png). Comprueba el [modo de protección activo](media/es/firewall.png) antes de iniciar el agente.

**Esta versión no incluye un filtro de red del sistema.** Las reglas se aplican a los hooks compatibles y al túnel gestionado. Otros flujos pueden pasar. Mantén activas las protecciones corporativas, la VPN y la gestión del dispositivo.

## Combina Guard con Veil

Veil → **Comprobación de privacidad → Exclusiones del proyecto → Usar las reglas de .gitignore**

Las reglas se aplican también en subcarpetas y a los archivos bajo control de Git. Desmarca esta opción para revisarlos también.

Prepara una copia enmascarada en Veil, activa la protección de Guard y verifica la sesión en Agent Pulse. [Revisa la transferencia](media/es/handoff.png) para ver los comandos registrados, los intentos de acceder al original y las denegaciones. El ejemplo independiente de Codex registra tres comandos, un intento de acceso al código fuente y una denegación. El recuento depende de las rutas que comunique el cliente. En Veil, revisa los nombres restaurados y guarda la propuesta por separado. Decide qué incluir en el commit de tu repositorio.

![Combina Guard con Veil](media/es/handoff.png)

## Terminal y MCP

Usa el ejecutable responsable del canal activo. Estos comandos comprueban el registro, el almacenamiento y la recuperación.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Abre **Ajustes → Comprobación del estado → Configurar MCP**, elige el cliente y revisa la configuración. Reinicia el cliente y ejecuta `guard_status`. Para usar `guard_preflight`, activa **Tareas protegidas con aprobación** y reinicia el cliente. El inicio protegido requiere una instantánea completa y tu aprobación en 90 segundos. Desde la vista previa del informe puedes exportar a PDF o TXT.

![Comprobación del estado](media/es/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Actualiza la misma tarjeta en cada paso. Indica su ID de 24 caracteres o un tipo único en el grupo. Reutiliza el ID devuelto. Omite `target` para el propio servidor MCP. El campo opcional `subject` admite hasta 96 caracteres y 240 bytes UTF-8. Omite instrucciones, secretos, rutas y datos personales. La etiqueta dura cinco minutos o hasta enviar `clear` sin asunto.

![Objetivo informado por el agente](media/es/goal.png)

[Aislamiento](media/es/isolation.png)

## Prepara la recuperación

En **Puntos de restauración**, guarda el estado de una carpeta antes de una tarea larga. Revisa la retención y el espacio disponible o elige una unidad externa en **Ajustes → Almacenamiento**. Las instantáneas programadas requieren que Guard esté abierto. Time Machine ofrece una vía independiente de recuperación.

Usa **Gestionar datos…** para exportar el historial cifrado. Guarda la clave por separado y verifica el archivo antes de borrar datos. Importa solo archivos de confianza. Para compartir un informe, elige las secciones necesarias en lugar de exportar el historial.

![Prepara la recuperación](media/es/storage.png)

[Historial de Guard](media/es/archive.png) · [Puntos de restauración](media/es/point.png)

## Límites de la reversión

- Comprueba que aparece **Instantánea lista** en el proyecto correcto. Si falta espacio o algún permiso, o la carpeta no está disponible, podría existir solo un registro de actividad. Mantén una copia de seguridad independiente.
- Una instantánea puede incluir archivos ocultos y credenciales. Protege los archivos exportados y lee los informes antes de compartirlos. Al borrar el historial puedes perder versiones necesarias para recuperar archivos.
- Los cambios de otros procesos en la misma carpeta pueden aparecer en la comparación. Una reversión no retira datos enviados, no anula llamadas a API remotas ni restaura todo el Mac.
- Una conexión puede transportar muchas solicitudes. El tráfico cifrado, los subprocesos y las herramientas que no usan hooks compatibles pueden ser visibles solo en parte. Si el agente no debe acceder al original, usa un sistema invitado aislado.

![Límites de la reversión](media/es/space.png)
