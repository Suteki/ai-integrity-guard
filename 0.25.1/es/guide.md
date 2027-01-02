# AI Integrity Guard · 0.25.1

[Guía de uso](https://suteki.github.io/ai-integrity-guard/0.25.1/es/) · [Descargar para Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)


### Primeros pasos

- [Resumen](#overview)
- [Instala Guard y comprueba la cobertura](#install)
- [Trabajo con agentes](#cases)
- [Límites de la reversión](#limits)

### Proyecto de ejemplo

- [Conserva la ruta y recupera la reserva de combustible](#moonpost)

### Instrucciones

- [Protección automática de agentes](#g-connect)
- [Ejecución protegida](#g-run)
- [Registro de actividad](#g-activity)
- [Sigue el trabajo de los agentes](#pulse)
- [Objetivo informado por el agente](#g-goal)
- [Resumen del comando · Conexión de red](#g-command)
- [Repetición](#replay)
- [Historial de sesiones](#g-history)
- [Puntos de restauración](#g-points)
- [Historial de Guard](#g-storage)
- [Agent Firewall](#g-rules)
- [Decide qué solicitudes permitir](#firewall)
- [Habilidades](#g-skills)
- [Estadísticas](#g-reports)
- [Aislamiento](#g-isolation)
- [Comprobación del estado](#g-recovery)
- [Combina Guard con Veil](#connected)
- [Prepara la recuperación](#recovery)

### Referencia

- [Atajos y preferencias](#shortcuts)
- [Accesibilidad](#accessibility)
- [Terminal y MCP](#terminal)
- [Referencia de la CLI](#cli-reference)
- [Herramientas MCP](#mcp-tools)
- [Modo sin conexión](#offline)
- [Controla una tarea en curso](#cancel)
- [Notas de la versión](#release)

<a id="overview"></a>

## Resumen

**AI Integrity Guard** es una app para macOS que te muestra qué hacen los agentes de programación con IA y te permite deshacer los cambios que no quieres conservar.

Antes de iniciar el agente, Guard puede guardar una instantánea local del proyecto. Durante la sesión puedes ver qué archivos modifica, qué herramientas ejecuta y a qué destinos se conecta. Revisa las diferencias de una o varias sesiones y restaura solo los archivos que elijas.

Guard funciona por sí solo. Combínalo con [Veil](https://suteki.github.io/veil/0.25.1/es/) para supervisar el trabajo con una copia enmascarada del código.

[GateCheck](https://github.com/Suteki/gatecheck) revisa los ajustes de seguridad de macOS, el DNS y los repositorios de Git sin modificar nada.

![De Kiro y cinco agentes a la selección de dos archivos y el registro de la reversión](../media/es/moonpost.gif)

*Moonpost, vuelo MP-07. Las pantallas de Guard son reales. Los agentes y el tráfico son ficticios. El ejemplo modifica cinco archivos en disco y revierte dos. Las cifras de CPU, cuotas y tokens son ilustrativas.* Los datos de Moonpost son ficticios, incluidos los identificadores de sesiones y tarjetas.

<a id="install"></a>

## Instala Guard y comprueba la cobertura

[Descargar para Mac · 0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

Al abrir de nuevo la app vuelves a la ventana activa de la misma cuenta de macOS. CLI y MCP pueden funcionar en paralelo.

Para cambiar el idioma, abre **Ajustes** y usa el menú del globo terráqueo de la esquina superior derecha.

1. Abre el DMG firmado y notarizado en un Mac con chip de Apple y macOS 14 o posterior. Arrastra **AI Integrity Guard** a Aplicaciones y ábrelo desde allí. Mantén una sola copia activa. Finaliza las grabaciones antes de sustituir la app.
2. Conecta tu cliente en **Ajustes → Protección**. Codex Desktop y CLI, Antigravity, Gemini CLI y Claude Code admiten hooks. Si el cliente te pide que confirmes la confianza en los hooks, revísalos y abre una sesión nueva. Para otra herramienta, usa **Ejecución protegida** e indica su comando.
3. Abre **Comprobación del estado** y ejecuta **Prueba de recuperación** con archivos desechables. Comprueba la carpeta, la reserva de espacio y el estado de la captura. Que un hook esté conectado no garantiza que exista una instantánea.

[Conexión de agentes](../media/es/protection.png) · [Historial de sesiones](../media/es/history.png) · [Actividad en directo](../media/es/activity.png)

![Instala Guard y comprueba la cobertura](../media/es/protection.png)

<a id="cases"></a>

## Trabajo con agentes

**Veo Codex. ¿Podré deshacer el próximo cambio?** Comprueba la [conexión del agente](../media/es/protection.png) y abre un chat nuevo en la carpeta del proyecto. Espera a que esté lista la instantánea de esa carpeta. Si falta espacio, aplaza la tarea. Liberarlo después no recupera los originales.

**Dos agentes y yo modificamos el mismo proyecto.** Selecciona las dos ejecuciones en el [historial de sesiones](../media/es/history.png). Deja `config.json` sin marcar para conservar tus cambios. Comprueba en la vista previa que solo se revertirán los archivos generados.

**Una habilidad nueva intenta contactar con un dominio desconocido.** Si Guard pide permiso, rechaza la solicitud. Revisa [el origen de la habilidad y quién la invocó](../media/es/skills.png). Compara el dominio con el servicio previsto. Una IP compartida no identifica al responsable.

**El consumo de tokens se disparó durante la noche.** Elige el día en [Estadísticas](../media/es/statistics.png) y compara agentes y modelos. Si el aumento proviene de la entrada en caché, consulta el importe real en la factura del proveedor.

![Registro de actividad](../media/es/suspicious.png)

<a id="limits"></a>

## Límites de la reversión

- Comprueba que aparece **Instantánea lista** en el proyecto correcto. Si falta espacio o algún permiso, o la carpeta no está disponible, podría existir solo un registro de actividad. Mantén una copia de seguridad independiente.
- Una instantánea puede incluir archivos ocultos y credenciales. Protege los archivos exportados y lee los informes antes de compartirlos. Al borrar el historial puedes perder versiones necesarias para recuperar archivos.
- Los cambios de otros procesos en la misma carpeta pueden aparecer en la comparación. Una reversión no retira datos enviados, no anula llamadas a API remotas ni restaura todo el Mac.
- Una conexión puede transportar muchas solicitudes. El tráfico cifrado, los subprocesos y las herramientas que no usan hooks compatibles pueden ser visibles solo en parte. Si el agente no debe acceder al original, usa un sistema invitado aislado.

![Límites de la reversión](../media/es/space.png)

<a id="moonpost"></a>

## Conserva la ruta y recupera la reserva de combustible

En el ejemplo de Moonpost, un agente mejora la ruta de reparto, pero también reduce la reserva de combustible y deja un archivo de depuración. Conserva la ruta y deshaz los dos cambios no deseados.

[Descarga Moonpost](../examples/moonpost-guard.zip) y descomprímelo en una carpeta nueva. No necesitas una cuenta de un proveedor de IA. El README incluido explica el comando de copia.

1. Pulsa **⌘N**, selecciona solo `Moonpost/Before`, elige **Comando personalizado** e introduce esta línea.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Pulsa **Preparar ejecución**. Comprueba la ruta y la instantánea inicial. Pulsa **Ejecutar**. Abre la [sesión](../media/es/session.png) y examina las [diferencias](../media/es/files.png). Hay 48 paquetes y tres paradas, pero solo queda un 5 % de reserva.
3. Marca únicamente `flight.json` y `debug.trace`. Elige **Previsualizar reversión… → Seguro**. Debe aparecer una sustitución y una eliminación. Si ves otras rutas, cancela.
4. Pulsa **Revertir · 2** y revisa el [registro de la reversión](../media/es/result.png). La reserva vuelve al 20 % y el archivo de depuración desaparece. Se conservan la ruta, el mapa y la prueba.

![Vista previa en modo seguro con una sustitución y una eliminación](../media/es/rollback.png)

También puedes revisar [los cambios agrupados en Agent Pulse](../media/es/batch.png). Para varias ejecuciones, selecciónalas en **Historial de sesiones** y revisa la vista previa conjunta. El modo seguro omite conflictos, lagunas en el historial y cambios de autoría incierta. Comprueba si hay ediciones superpuestas antes de cambiar de política. Crea un punto de restauración antes de trabajar con varios agentes.

<a id="g-connect"></a>

## Protección automática de agentes

**Configurar agentes** · Guard hará una copia de seguridad de los archivos de configuración existentes antes de modificarlos. Tras actualizar, reinicia el cliente o vuelve a conectar MCP.

**Pausar supervisión** → **Reanudar supervisión**

Finaliza las tareas protegidas antes de pausar. Los agentes siguen ejecutándose sin supervisión, nuevas instantáneas ni comprobaciones. La supervisión seguirá en pausa tras reiniciar.

**Ajustes → Protección → Protección automática de agentes** · Se activa de forma predeterminada para los agentes conectados. Desmarca la casilla para pausar la grabación automática y la revisión de direcciones. La opción se mantiene al reconectar.

Prueba la integración en un proyecto desechable. Pide al agente que cree solo `check.txt` y abre el registro correspondiente en Guard.

1. **Ajustes → Protección → Protección automática de agentes → Conectar** (⌘,). Conecta cada cliente que uses e inicia una sesión nueva.
2. **Comprobar canal**. La prueba solo confirma la comunicación. No crea una instantánea.
3. Antes de confiarle el proyecto real, busca el estado **Instantánea lista**.

### Cliente

- **Codex Desktop / CLI** · Aprueba los comandos de Guard en Hooks. La grabación abarca desde la petición hasta la notificación de finalización.
- **Antigravity** · Varias llamadas al modelo pueden formar parte del mismo registro. Espera a que termine la petición principal.
- **Gemini CLI** · Comprueba el inicio y el final del turno del agente o el cierre de la sesión.
- **Claude Code** · Comprueba la petición y el evento de parada, fallo o fin de sesión.

**Solo registro · Sin instantánea**. Comprueba el espacio reservado o usa una carpeta menor. El registro por sí solo no permite restaurar archivos.

**Desconectar**. Espera a que termine la tarea antes de desconectar el cliente.

![Protección automática de agentes](../media/es/protection.png)

![Protección automática de agentes](../media/es/integrations.png)

<a id="g-run"></a>

## Ejecución protegida

Elige una carpeta vacía fuera del repositorio. Ejecuta `touch check.txt` una sola vez. Debería aparecer un único archivo nuevo.

1. **⌘N → Elegir carpeta → Comando personalizado**. Elige un comando no interactivo sin contraseñas ni claves.
2. **Proteger otra carpeta**. Comprueba los archivos ocultos y las carpetas adicionales.
3. **Preparar ejecución → Ejecutar** → Archivos → Diferencias

**Ajustes → Integraciones → Añadir agente personalizado**. Selecciona el ejecutable del agente. Un intérprete compartido como Node.js puede incluir procesos ajenos.

**Cursor / GitHub Copilot** · **Integraciones → Copiar ajustes de eventos**. Revisa el fragmento e integra las entradas pertinentes en la configuración del cliente. Copiar no cambia nada por sí solo. Los eventos solos no crean instantáneas.

**Ajustes → Supervisión → Detectar procesos de agentes en segundo plano**. Los eventos de carpeta no identifican quién modificó un archivo. Crea un punto de restauración antes de hacer cambios.

![Ejecución protegida](../media/es/launch.png)

![Historial de sesiones](../media/es/batch.png)

<a id="g-activity"></a>

## Registro de actividad

Si un proceso lee un archivo mientras otro envía datos, comprueba quién inició cada proceso antes de relacionarlos.

1. **⇧⌘L → Agent Pulse → Árbol**. Busca por PID y abre el nodo hijo. Comprueba el proceso padre y el tiempo transcurrido.
2. **Recursos**. Los totales de cada agente incluyen los procesos secundarios. Las barras se muestran en relación con el valor máximo de cada columna.
3. **Destinos**. Las flechas indican el sentido del tráfico. Compartir una dirección no demuestra que los agentes se comuniquen entre sí.
4. **⇧⌘A → Registro de actividad → 15 min → Pausar**. Solo se pausa la vista. La grabación continúa.
5. **Mostrar solo entradas marcadas** · Ruta, agente o dirección

**Red → Diagnóstico de esta ejecución** · Recibido / Enviado / Conexiones / Solicitudes de integración

![Registro de actividad](../media/es/activity.png)

![Ejecución protegida](../media/es/session.png)

<a id="pulse"></a>

## Sigue el trabajo de los agentes

En **Todos los grupos**, activa **Solo activos** para ver las ramas activas y sus nodos superiores. Mueve la ventana al monitor que prefieras y abre una tarjeta a pantalla completa. Esc vuelve a la vista anterior. **Minimizar en la barra** mantiene la supervisión. Pulsa un grupo minimizado o elige **Restaurar todo**.

![Kiro, RTK, un anonimizador y cinco ramas en Agent Pulse](../media/es/tree.png)

En **Agent Pulse**, abre un nodo para identificar su origen, la actividad observada, el tiempo y los datos disponibles de archivos o red. En la demostración, Kiro delega a través de RTK y un anonimizador en Codex, Antigravity, Claude Code y dos agentes locales llamados Qwen3 y Qwen4. El ejercicio descargable ejecuta un único comando local.

- Compara el [consumo de recursos](../media/es/resources.png) por proceso. La vista Cronología muestra las tareas que coincidieron en el tiempo. En Destinos puedes agrupar las conexiones. Oculta las vistas que no uses en Ajustes.
- En [Estadísticas](../media/es/statistics.png), filtra el calendario por agente y modelo. El color identifica al más activo y la intensidad refleja la actividad conjunta. Compara los tokens de entrada, en caché y de salida, además de las cuotas comunicadas. El ahorro de RTK es una estimación basada en las mediciones disponibles. Un dato ausente indica que Guard no dispone de esa lectura.
- Revisa la [actividad marcada](../media/es/suspicious.png) y las [habilidades](../media/es/skills.png). Una descarga que pasa directamente a un intérprete merece una revisión. Comprueba el origen, los archivos y quién invocó la habilidad antes de eliminarla. Una alerta por sí sola no demuestra una intención maliciosa.

[Objetivo informado por el agente](#g-goal) · [Resumen del comando · Conexión de red](#g-command) · [Repetición](#replay)

<a id="g-goal"></a>

## Objetivo informado por el agente

[`guard_set_goal`](#mcp-tools) · `--workflow`

Actualiza la misma tarjeta en cada paso. Indica su ID de 24 caracteres o un tipo único en el grupo. Reutiliza el ID devuelto. Omite `target` para el propio servidor MCP. El campo opcional `subject` admite hasta 96 caracteres y 240 bytes UTF-8. Omite instrucciones, secretos, rutas y datos personales. La etiqueta dura cinco minutos o hasta enviar `clear` sin asunto.

**Objetivo informado por el agente** · `landingReserve`

**Evento** · `RouteTests.testReserve`

![Objetivo informado por el agente · landingReserve](../media/es/goal.png)

**Supervisión → Mostrar detalles de la tarea en Agent Pulse**

![Mostrar detalles de la tarea en Agent Pulse](../media/es/monitoring.png)

Los datos de Moonpost son ficticios, incluidos los identificadores de sesiones y tarjetas.

<a id="g-command"></a>

## Resumen del comando · Conexión de red

El puerto 443 se suele usar para HTTPS. La dirección y el puerto por sí solos no revelan el propósito exacto.

Abre la tarjeta de RTK o bash para ver el resumen del comando y el nombre de la prueba si está disponible. Los puntos suspensivos ocultan argumentos. Comprueba el PID y el protocolo de la conexión. Una dirección y un puerto coincidentes o una solicitud simultánea al modelo solo dan pistas sobre el motivo del tráfico. Desactiva **Mostrar detalles de la tarea en Agent Pulse** antes de compartir la pantalla.

![Resumen del comando · RouteTests.testReserve](../media/es/command.png)

![Conexión de red · 192.0.2.5:443](../media/es/destination.png)

ID de tarjeta MCP · [`guard_set_goal`](#mcp-tools)

Los datos de Moonpost son ficticios, incluidos los identificadores de sesiones y tarjetas.

<a id="replay"></a>

## Repetición

[Ver demo](../media/es/review.gif)

**Todos los grupos → Por aplicación** · Compara todos los grupos o reúne los procesos por aplicación. Dos PID pueden pertenecer al mismo chat.

**⌥⌘L** · **Observar a pantalla completa** · Primero mueve la ventana a la pantalla deseada. Pulsa Esc para volver.

### Agent Pulse → Mapa → Repetición

Elige agente, proyecto y canales. Haz clic en la línea de tiempo o usa ← y → cuando tenga el foco. La barra espaciadora inicia o pausa la reproducción. Cambiar de vista conserva la posición.

**Pausar en riesgos** · Pausa la reproducción en cada evento marcado. La grabación continúa.

**Añadir marcador → Marcadores** · Guarda el evento actual y vuelve a él con el menú adyacente. Al borrar el historial se eliminan los marcadores.

### Intervalo seleccionado

**Comparar → Eventos** · Fija A y B o arrastra con Mayús. Los filtros de eventos acotan la lista. Compara la primera y la última instantánea disponibles en el intervalo. La diferencia no prueba quién editó el archivo ni cuándo.

**Comparar → Instantáneas → Previsualizar reversión** · En la ventana principal, elige sesiones completas con ambas instantáneas. Los filtros de eventos no limitan los archivos. Revisa las rutas y desmarca los cambios que no quieras revertir antes de confirmar. Guard omite los conflictos.

**Informe** · Exporta el intervalo seleccionado o visible a PDF o TXT.

Define A y B con marcadores. En **Comparar → Archivos**, pulsa un evento de archivo para ir a él incluso sin instantánea. El recuento de riesgos y el informe siguen el intervalo. Para comparar contenidos necesitas instantáneas. Los filtros no limitan la reversión a los archivos visibles.

![Repetición](../media/es/replay.png)

![Repetición · Comparar](../media/es/interval.png)

![Repetición · Archivos](../media/es/interval-files.png)

<a id="g-history"></a>

## Historial de sesiones

Si dos agentes cambiaron `route.json`, pausa ambos y guarda tus propias modificaciones por separado.

1. **⌘2 → ⌘F** · Proyecto, archivo, agente o PID. Las sesiones sin instantáneas figuran en el registro. No permiten confirmar que los archivos sigan intactos.
2. **Mapa de cambios** → `route.json`
3. **Archivos → Antes / Después / Diferencias**. Comprueba si la versión posterior contiene cambios que quieres conservar.
4. **Seleccionar sesiones → Ver cambios → Previsualizar reversión** (⇧⌘R). Selecciona ambas ejecuciones. Quita los filtros y comprueba todas las rutas seleccionadas, incluidas las eliminaciones, antes de confirmar.

### Previsualizar reversión

- **Seguro**. Omite conflictos, lagunas y cambios de autoría incierta.
- **Combinar cambios**. Conserva los cambios de texto compatibles. Omite archivos con conflictos pendientes.
- **Restauración completa**. Restaura las rutas de cada proyecto al inicio de la primera sesión seleccionada. Podrías sobrescribir cambios posteriores.

**Deshacer reversión**. Para deshacer la reversión, abre el nuevo registro, revisa el plan inverso y confírmalo. Si hay varios proyectos, revisa cada registro por separado.

![Historial de sesiones](../media/es/files.png)

![Historial de sesiones](../media/es/history.png)

<a id="g-points"></a>

## Puntos de restauración

Guarda el estado inicial antes de una migración. Incluye la fecha en el nombre.

1. **⇧⌘S → Nombre del punto de restauración → Guardar punto de restauración**. Espera a que terminen las escrituras. Revisa la carpeta y los elementos omitidos.
2. **Puntos de restauración → Comparar con el Mac**. Tras la migración, compara las diferencias y elige solo las rutas que quieras restaurar.
3. **Ajustes → Almacenamiento → Programar mientras Guard esté en ejecución → Elegir carpeta para la programación**. Elige el intervalo y mantén Guard en ejecución.
4. **Elegir almacenamiento externo**. Usa una unidad compatible con una capacidad al menos igual a la del disco interno. Déjala conectada para leer las versiones.

**Iniciar copia de seguridad de Time Machine**. Primero configura un disco de Time Machine en Ajustes del Sistema. Los puntos de restauración de Guard funcionan de forma independiente.

![Puntos de restauración](../media/es/point.png)

![Conserva la ruta y recupera la reserva de combustible](../media/es/result.png)

<a id="g-storage"></a>

## Historial de Guard

Antes de cambiar de Mac, finaliza las grabaciones y conecta las unidades que contienen versiones guardadas.

1. **Ajustes → Almacenamiento → Gestionar datos** · Historial de Guard
2. **Exportar → He guardado la clave → Elegir carpeta y exportar**. Guarda el archivo fuera del proyecto.
3. **Importar → Elegir archivo → Clave del archivo → Verificar archivo**. Guarda la clave separada del archivo. Verifica el archivo antes de borrar el historial.
4. **Importar**. Importa solo tus propios archivos. Los proyectos quedan intactos.

**Borrar todo**. El borrado incluye puntos fijados y versiones vinculadas en las unidades conectadas.

![Historial de Guard](../media/es/archive.png)

![Prepara la recuperación](../media/es/storage.png)

<a id="g-rules"></a>

## Agent Firewall

Prueba con un dominio ficticio antes de decidir cuánto tiempo autorizar un servicio real.

1. **Seguridad → Agent Firewall → Protección inteligente**. Solo cubre las llamadas a herramientas compatibles y el túnel gestionado.
2. **Lista de riesgos → Preguntar**. Añade `orbit.example`. La regla también cubre `data.orbit.example`.
3. **Permitir una vez / Sesión actual**. Una llamada o conexión, o hasta el final del turno o la ejecución protegida.
4. **Excepciones → Revocar**. Los bloqueos explícitos tienen prioridad.

**Añadir regla → Destino → Puerto → Duración** · Durante 1 hora / Durante 24 horas

**Lista de riesgos → Archivo** · Importar / Exportar lista personal / Exportar la lista completa

**HaGeZi TIF Mini** · Descargar → Aplicar → Actualizar cada 8 horas

**Gestionar HTTPS → Cerrar conexión**. Para un comando protegido, usa un cliente compatible con un proxy CONNECT con autenticación. Esto podría interrumpir una transferencia. El agente podrá volver a conectarse.

**Lista de bloqueo de agentes → Bloquear carpeta**. La carpeta y todo su contenido se bloquean desde la próxima ejecución protegida. Las reglas se aplican a todos los agentes en los inicios protegidos. Los permisos de las demás apps no cambian.

![Agent Firewall](../media/es/access.png)

![Conexión de red](../media/es/connection.png)

<a id="firewall"></a>

## Decide qué solicitudes permitir

![Una solicitud a un subdominio ficticio coincide con la regla del dominio superior](../media/es/prompt.png)

En **Seguridad → Agent Firewall**, elige **Protección inteligente**. En **Seguridad → Lista de riesgos**, elige **Preguntar**. Abre la [lista de destinos](../media/es/threats.png), añade `orbit.example` y elige la política de consulta para las llamadas compatibles. La regla también cubre `data.orbit.example`. Puedes bloquear la llamada o permitirla una vez, durante la sesión o mediante una regla guardada. Retira las excepciones permanentes cuando dejes de necesitarlas.

- Usa **Supervisión** para observar coincidencias, **Preguntar primero** para revisar destinos desconocidos o **Bloqueo estricto** para exigir permisos explícitos en las solicitudes cubiertas. Delimita el servidor, el puerto, el agente y la duración de cada regla. Importa o exporta listas desde **Archivo**. De una URL se toma solo el nombre del servidor. Revisa la lista opcional de HaGeZi antes de aplicarla o activar su actualización automática.
- Para un comando protegido compatible, activa **Gestionar HTTPS**. El cliente debe admitir un proxy CONNECT con autenticación. [Cerrar conexión](../media/es/connection.png) interrumpe un flujo gestionado. Añade una regla de bloqueo para impedir nuevas conexiones cubiertas. La captura muestra un flujo simulado.
- Revisa por separado las [reglas de archivos y carpetas](../media/es/access.png). Comprueba el [modo de protección activo](../media/es/firewall.png) antes de iniciar el agente.

**Esta versión no incluye un filtro de red del sistema.** Las reglas se aplican a los hooks compatibles y al túnel gestionado. Otros flujos pueden pasar. Mantén activas las protecciones corporativas, la VPN y la gestión del dispositivo.

<a id="g-skills"></a>

## Habilidades

Si se ejecuta un script desconocido, compara la ruta de la habilidad del evento con las copias instaladas.

1. **⇧⌘K → Habilidades → Biblioteca** · Buscar habilidades
2. **Seguridad → Habilidades → Comprobar ahora**. Guard comprueba las instrucciones y los scripts en tu Mac sin ejecutarlos. Revisa las marcas en su contexto. Un análisis sin coincidencias no garantiza la seguridad.
3. **Analizar al iniciar**. Despliega una alerta. Lee la línea en su contexto y revisa los archivos omitidos.
4. **Biblioteca → Mover a la papelera**. Espera a que deje de utilizarse la habilidad. Eliminar la copia afecta a toda la carpeta y a los agentes que la comparten. Si hace falta, recupérala de la Papelera.

**Seguridad → Actividad** · Descarga enviada directamente a un intérprete / Cambios en el inicio o en los hooks / Dirección en la lista de riesgos

![Habilidades](../media/es/skills.png)

<a id="g-reports"></a>

## Estadísticas

Si el consumo se dispara, compara el mismo día con y sin las entradas en caché.

1. **⇧⌘U → Agentes y modelos → Sin incluir la caché**. En el calendario, elige Sesiones para las fuentes sin recuentos de tokens.
2. **Calendario de actividad → Diario / Semanal / Acumulado** · Mostrar clasificación
3. **Fuentes de datos y cuotas**. Las cuotas no dependen del periodo seleccionado.
4. **Informe → Contenido del informe → Mostrar gráficos → PDF / TXT**

**Resumen → Informe → Informe completo**. Elige las secciones necesarias o el informe completo. Revisa la vista previa antes de compartirlo.

![Estadísticas](../media/es/statistics.png)

<a id="g-isolation"></a>

## Aislamiento

Deja espacio para un disco virtual de 64 GiB y su copia de trabajo. Usa un proyecto de prueba sin secretos.

1. **Aislamiento → Crear a partir de IPSW → Carpeta vacía → Configurar sistema básico**. Instala tus herramientas y apaga el sistema invitado.
2. **Elegir proyecto → Ejecutar una copia independiente**. Revisa los archivos ocultos en `Input`. Ejecuta el agente en el sistema invitado. Guarda los resultados en `Export/Project` o `Export/Other` y apaga el sistema invitado.
3. **Revisar selección → Solo archivos del proyecto**. Revisa las rutas relativas y el plan de importación antes de confirmar.
4. **Todos los cambios → Elegir destino para otros resultados**. Elige una carpeta aparte para los resultados adicionales.

![Aislamiento](../media/es/isolation.png)

![Ejecución protegida](../media/es/launch.png)

<a id="g-recovery"></a>

## Comprobación del estado

Si un agente aparece sin una instantánea válida, revisa la protección antes de la próxima petición.

1. **Ajustes → Comprobación del estado → Puntuación de protección · 24 horas**. Porcentaje de grabaciones automáticas finalizadas con instantáneas completas.
2. **Prueba de recuperación**. La prueba usa un proyecto temporal. Superar la prueba no verifica las instantáneas anteriores.
3. **Historial y llavero**. Comprueba el acceso a la clave y al diario.
4. **Exportar diagnóstico**. Solo resultados y recuentos de la comprobación. Sin rutas, contenido de archivos ni claves.

**Ajustes → Comprobación del estado → Exportar apariencia / Importar apariencia**

![Comprobación del estado](../media/es/health.png)

![Puntos de restauración](../media/es/point.png)

<a id="connected"></a>

## Combina Guard con Veil

Veil → **Comprobación de privacidad → Exclusiones del proyecto → Usar las reglas de .gitignore**

Las reglas se aplican también en subcarpetas y a los archivos bajo control de Git. Desmarca esta opción para revisarlos también.

Prepara una copia enmascarada en Veil, activa la protección de Guard y verifica la sesión en Agent Pulse. [Revisa la transferencia](../media/es/handoff.png) para ver los comandos registrados, los intentos de acceder al original y las denegaciones. El ejemplo independiente de Codex registra tres comandos, un intento de acceso al código fuente y una denegación. El recuento depende de las rutas que comunique el cliente. En Veil, revisa los nombres restaurados y guarda la propuesta por separado. Decide qué incluir en el commit de tu repositorio.

![Combina Guard con Veil](../media/es/handoff.png)

<a id="recovery"></a>

## Prepara la recuperación

En **Puntos de restauración**, guarda el estado de una carpeta antes de una tarea larga. Revisa la retención y el espacio disponible o elige una unidad externa en **Ajustes → Almacenamiento**. Las instantáneas programadas requieren que Guard esté abierto. Time Machine ofrece una vía independiente de recuperación.

Usa **Gestionar datos…** para exportar el historial cifrado. Guarda la clave por separado y verifica el archivo antes de borrar datos. Importa solo archivos de confianza. Para compartir un informe, elige las secciones necesarias en lugar de exportar el historial.

![Prepara la recuperación](../media/es/storage.png)

<a id="shortcuts"></a>

## Atajos y preferencias

Usa estos atajos en la aplicación. Cierra primero los cuadros de diálogo. La búsqueda se limita a la lista actual.

- `⌘,` · Ajustes
- `⌘1` · Resumen
- `⌘2` · Historial de sesiones
- `⌘N` · Ejecución protegida
- `⇧⌘S` · Crear punto de restauración
- `⌥⌘G` · Centro de protección
- `⌥⌘L` · Abrir la vista general de agentes en otra ventana
- `⇧⌘L` · Mapa de agentes
- `⇧⌘A` · Registro de actividad
- `⇧⌘U` · Estadísticas
- `⇧⌘K` · Habilidades

### Ajustes → Apariencia

Sistema · Claro · Oscuro · MIL

### AI Integrity Guard → Buscar actualizaciones…

Termina las tareas y guarda el trabajo antes de actualizar. Vuelve a abrir la aplicación desde Aplicaciones y comprueba la versión.

### AI Integrity Guard → Enviar comentarios…

Indica la versión, los pasos y el resultado esperado. Elimina rutas privadas, claves y texto del proyecto antes de enviar.

![Atajos y preferencias](../media/es/views.png)

<a id="accessibility"></a>

## Accesibilidad

**Ajustes → Apariencia → Accesibilidad** · Elige un perfil de visión del color o el modo monocromo. Activa las formas y aumenta el contraste. Cada app tiene sus propios ajustes.

**Paleta de colores**

- Protanopía · rojo

- Deuteranopía · verde

- Tritanopía · azul

- Monocromo

- Usar formas y patrones

- Aumentar el contraste

![Accesibilidad](../media/es/appearance.png)

<a id="terminal"></a>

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

![Comprobación del estado](../media/es/health.png)

<a id="cli-reference"></a>

## Referencia de la CLI

Ejecuta los ejemplos en Terminal. Sustituye los marcadores en mayúsculas por tus valores. Pon entre comillas las rutas con espacios.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

| Comando | Resultado |
| --- | --- |
| `--version` · `--help` | Comprueba la versión instalada y los argumentos admitidos. |
| `--status` | Canal, hooks y espacio en disco. Si aparece `mismatch`, usa la copia en ejecución. |
| `--health-json` | Grabaciones activas y cobertura de las instantáneas. El registro puede requerir acceso al llavero. |
| `--activity [AGENT]` | Grabaciones automáticas finalizadas que empezaron en las últimas 24 horas. Los bytes ausentes indican que no hubo medición. |
| `--usage` | Tokens de hoy, sesiones activas y cuotas en caché. |
| `--recovery-test` | Prueba la recuperación con archivos temporales. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Guarda un resumen en un archivo nuevo. |
| `--mcp-config [--with-journal] [--workflow]` | Muestra la configuración del cliente. Reinícialo tras cambiarla. |
| `--mcp [--with-journal] [--workflow]` | Servidor local por entrada y salida estándar. Control-D termina una prueba manual. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

Un archivo modificado en dos ejecuciones cuenta dos veces. Sin una instantánea inicial pueden faltar cambios. Comprueba la cobertura antes de interpretar un cero.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Para supervisar un servidor local de confianza, guarda la configuración anterior. Cambia solo el comando y los argumentos, reinicia el cliente y comprueba Agent Pulse. Para desconectar, restaura la entrada original.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

El cliente puede reenviar los resultados. Evita incluir secretos en los argumentos.

![GuardApp --help](../media/cli.png)

<a id="mcp-tools"></a>

## Herramientas MCP

Muestra la configuración del cliente. Reinícialo tras cambiarla.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| Acceso | Resultado |
| --- | --- |
| `guard_status` | Canal, hooks y espacio en disco. Si aparece `mismatch`, usa la copia en ejecución. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Resultado |
| --- | --- |
| `guard_coverage` | Grabaciones activas y cobertura de las instantáneas. El registro puede requerir acceso al llavero. |
| `guard_activity {"agent":"Codex"}` | Grabaciones automáticas finalizadas que empezaron en las últimas 24 horas. Los bytes ausentes indican que no hubo medición. |
| `guard_usage` | Tokens de hoy, sesiones activas y cuotas en caché. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Texto o PDF en base64. |

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Resultado |
| --- | --- |
| `guard_preflight` | Comprueba la disponibilidad antes de editar. |
| `guard_start` | Selecciona y confirma la carpeta. Espera a ver `"snapshot": "complete"`. |
| `guard_finish` | Finaliza en el mismo servidor y revisa los cambios en Guard. No se revierte nada. |
| `guard_set_goal` | ID de tarjeta MCP · [`subject`](#g-goal) |

### guard_set_goal

[Objetivo informado por el agente](#g-goal) · `target` · `subject`

ID de tarjeta MCP · `0123456789abcdef01234567` · Moonpost

```jsonl
{"goal":"search","subject":"landingReserve","target":"session"}
{"goal":"test","subject":"landingReserve","target":"0123456789abcdef01234567"}
{"goal":"clear","target":"0123456789abcdef01234567"}
```

Si aparece `"ready": false`, comprueba la aplicación firmada de Guard, el almacenamiento y las grabaciones activas antes de volver a intentarlo. Tras una desconexión, revisa la instantánea inicial en Guard. Para Veil basta con `veil_start`.

El cliente puede reenviar los resultados. Evita incluir secretos en los argumentos.

Estos ajustes solo se aplican a este servidor. Revisa por separado los demás permisos de archivos y shell del cliente.

### Si falta una herramienta

Cambia los argumentos de la entrada existente sin añadir otro servidor. Reinicia el cliente y consulta las herramientas. Comprueba la ruta del ejecutable después de actualizar. Para desconectar, quita la entrada y reinicia el cliente.

![Resumen del comando](../media/es/command.png)

<a id="offline"></a>

## Modo sin conexión

Abre **Ajustes → Privacidad** para consultar los datos locales, las conexiones y la integridad de la app. Activa **Modo sin conexión** para suspender la búsqueda y descarga de actualizaciones, la verificación remota y el envío de comentarios. Puedes seguir verificando la firma local. Guard también suspende las actualizaciones de la lista de amenazas, las consultas de IP y las nuevas conexiones por su túnel gestionado.

Actívalo en cada app por separado. No aísla a otros agentes, navegadores ni servicios del sistema. Desactívalo para volver a recibir actualizaciones.

![Modo sin conexión](../media/es/privacy.png)

<a id="cancel"></a>

## Controla una tarea en curso

- Al preparar una instantánea o una reversión verás el paso actual y el tiempo transcurrido. Puedes cancelar o pulsar Esc antes de iniciar la restauración. Una vez iniciada la escritura del registro o la restauración de un archivo, Guard la completa.
- Para iniciar una sesión protegida desde CLI o MCP se necesita un estado inicial completo y aprobación local en 90 segundos. Si el cliente se desconecta, se anula la solicitud pendiente.
- Si dejas de esperar a Time Machine, recuperas el control de Guard. macOS puede continuar el respaldo. Las demás grabaciones siguen activas.

Revisa las tareas activas antes de salir. Abre Guard a mano para reanudar la protección. Autoriza el acceso al llavero en la ventana principal antes de pedir resúmenes del registro.

![Historial de Guard](../media/es/archive.png)

<a id="release"></a>

## Notas de la versión

[Notas de la versión · v0.25.1.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

[Sigue el trabajo de los agentes](#pulse) · En **Todos los grupos**, activa **Solo activos** para ver las ramas activas y sus nodos superiores. Mueve la ventana al monitor que prefieras y abre una tarjeta a pantalla completa. Esc vuelve a la vista anterior. **Minimizar en la barra** mantiene la supervisión. Pulsa un grupo minimizado o elige **Restaurar todo**.

[Resumen del comando · Conexión de red](#g-command) · Abre la tarjeta de RTK o bash para ver el resumen del comando y el nombre de la prueba si está disponible. Los puntos suspensivos ocultan argumentos. Comprueba el PID y el protocolo de la conexión. Una dirección y un puerto coincidentes o una solicitud simultánea al modelo solo dan pistas sobre el motivo del tráfico. Desactiva **Mostrar detalles de la tarea en Agent Pulse** antes de compartir la pantalla.

[Repetición](#replay) · Define A y B con marcadores. En **Comparar → Archivos**, pulsa un evento de archivo para ir a él incluso sin instantánea. El recuento de riesgos y el informe siguen el intervalo. Para comparar contenidos necesitas instantáneas. Los filtros no limitan la reversión a los archivos visibles.

[Herramientas MCP](#mcp-tools) · `guard_set_goal` · `subject` · `target`

### Instalación


Finaliza las grabaciones y abre el DMG firmado con Developer ID en un Mac con chip de Apple y macOS 14 o posterior. La app muestra 0.25.1. Para las actualizaciones automáticas se usa el número de cuatro partes 0.25.1.0. Descarga el archivo de suma de verificación junto al DMG y ejecuta este comando en esa carpeta.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

Después de instalar la aplicación, comprueba el espacio libre y la cobertura de las instantáneas. Un registro de actividad por sí solo no permite restaurar archivos.

![Repetición · Comparar](../media/es/interval.png)
