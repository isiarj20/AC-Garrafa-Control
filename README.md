# AC garrafa monitor

Automatización de los dos splits Mitsubishi y de la boya de la garrafa de
condensados mediante GitHub Actions, cron-job.org, Shelly Cloud y MELCloud.
No requiere un equipo local encendido.

El objetivo es apagar los splits de forma normal por MELCloud antes de cortar
la alimentación. El relé del Shelly 1PM es el último recurso. Al vaciar la
garrafa se intenta restaurar solamente los splits que estaban encendidos
cuando se detectó el llenado.

## 1. Repositorio y ejecución

El repositorio es público para utilizar GitHub Actions con runners estándar
sin consumir la cuota de minutos de un repositorio privado. Las credenciales
deben permanecer en los Secrets, no en el código ni en el historial.

- El workflow `.github/workflows/monitor.yml` mantiene un cron interno de GitHub
  cada cinco minutos y permite `workflow_dispatch` (ejecución manual).
- GitHub puede retrasar u omitir ejecuciones programadas. Por eso se configuró
  un cron externo en **cron-job.org** que lanza el workflow cada cinco minutos
  mediante `workflow_dispatch` durante la temporada de aire acondicionado.
- Al acabar el verano se desactiva el cron externo (no se elimina). Hay que
  volver a activarlo antes de la temporada de uso. El cron interno permanece.
- El grupo de concurrencia del workflow evita ejecuciones simultáneas que
  puedan pisarse el estado.
- No se guardan las credenciales del cron externo en el repositorio.

## 2. Shelly 1PM (Gen1) y protección de emergencia

- En Settings → Input/Output se configura el modo de SW como **Detached**:
  la boya no corta automáticamente el relé al cambiar de posición.
- Cloud Control debe estar activado.
- La lógica de la entrada está invertida: SW=1 indica garrafa vacía y SW=0,
  garrafa llena.
- Hay una escena de seguridad configurada en Shelly que corta el relé si la
  boya permanece levantada 15 minutos. Esta protección no depende de la
  ejecución del workflow en GitHub. Si interviene la escena, el rearme del
  relé se realiza manualmente desde la app de Shelly.
- Si es el propio script el que corta el relé y registra `relay_fallback`,
  lo reconecta al detectar la garrafa vacía, con una espera de 45 segundos
  para el arranque de los adaptadores Wi-Fi antes de restaurar los splits.

## 3. Secrets (Settings → Secrets and variables → Actions)

| Secret | De dónde sacarlo |
|---|---|
| `SHELLY_AUTH_KEY` | App Shelly → ajustes del usuario → Authorization cloud key |
| `SHELLY_SERVER_URI` | Servidor indicado junto a la key (ejemplo: shelly-42-eu.shelly.cloud) |
| `SHELLY_DEVICE_ID` | Ajustes del 1PM → Device Information → Device ID |
| `MELCLOUD_EMAIL` | Email de MELCloud |
| `MELCLOUD_PASSWORD` | Contraseña de MELCloud |

No es necesario configurar los DeviceID de los splits manualmente: MELCloud
los devuelve al consultar sus dispositivos ATA. El script
`scripts/list_melcloud_devices.py` permite comprobarlos desde un ordenador
de forma opcional, sin dejar un servicio local ejecutándose.

## 4. Funcionamiento

1. Una sola lectura de la boya basta para confirmar el cambio. Se eliminó
   deliberadamente la doble confirmación para no añadir cinco minutos de
   espera a un sondeo de cinco minutos y reducir el riesgo de desbordamiento.
2. Al detectar la garrafa llena se consulta a MELCloud qué splits están
   encendidos. Se guarda la foto original en `state.json` y se sube a GitHub
   con el estado `off_prepared` **antes de enviar ninguna orden de apagado**.
3. Se envía el apagado a los splits encendidos. Cuando las órdenes terminan,
   se guarda `off_sent` y la hora del envío. Si alguna orden falla o el
   workflow se interrumpe, el siguiente sondeo conserva la foto inicial y
   reintenta apagar los splits que sigan encendidos si el relé sigue conectado.
   Si el relé ya está cortado, no se rearma por ese motivo.
4. Si el consumo medido por el Shelly baja de 15 W, se considera confirmado
   el apagado. Si sigue por encima tras 10 minutos desde el envío de las
   órdenes, el script corta el relé y registra `relay_fallback`.
   La escena de Shelly sigue siendo una protección adicional si falla el
   script, GitHub o MELCloud.
5. Al detectar la garrafa vacía se intenta encender exclusivamente los
   splits que estaban encendidos en la foto original. Esto puede encenderlos
   incluso muchas horas después del llenado: es el comportamiento actual.
   Si el relé fue cortado por la escena externa (y no por el fallback del
   script), no se rearma automáticamente.
6. Se registra cada ejecución completada en `history.log` y se guarda el
   estado con un commit, incluso si no ha cambiado nada relevante; el log
   conserva como máximo 30.000 líneas. El guardado previo al apagado añade
   un commit adicional únicamente al detectar un nuevo llenado.

## 5. Parámetros en scripts/monitor.py

| Parámetro | Valor | Función |
|---|---:|---|
| `FALLBACK_MINUTES` | 10 | Margen desde las órdenes de apagado antes del corte por el script |
| `STANDBY_POWER_W` | 15 W | Umbral de consumo considerado apagado |
| `RELAY_BOOT_GRACE_SECONDS` | 45 s | Espera tras el rearme del relé por fallback del script |

## 6. Comprobaciones al inicio de temporada

- Rehabilitar el cron externo y comprobar en Actions que aparecen ejecuciones
  frecuentes del tipo `workflow_dispatch`.
- Verificar que Shelly Cloud y MELCloud responden, y que la escena de seguridad
  sigue configurada y operativa.
- Realizar una prueba supervisada de llenado y vaciado antes de confiar en
  la automatización sin supervisión.
- Revisar `history.log` y `state.json` para comprobar los cambios de estado.

La API de MELCloud utilizada no es oficial y puede cambiar sin previo aviso.
El histórico es público, por lo que las mediciones de consumo y los estados
del equipo son visibles; no deben incluir claves, contraseñas ni tokens.
