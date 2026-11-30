# Estudio de Premium Mod para TF2

*Estudio del 30-11-2026 sobre la versión 3.0.0-rc21 del repositorio `Claudiosilvag/PremiumMod---TF2`. El objetivo es entender las variables antes de adaptarlas y subir el plugin a un servidor privado de Team Fortress 2.*

El Excel complementario `notas/variables_premium_mod.xlsx` tiene las mismas variables, con una columna para anotar los valores elegidos para nuestro servidor.

## 1. Qué es

Es un **plugin de SourceMod para TF2**, escrito en SourcePawn. Se llama "Premium Mod — Rebuilt" y es una reescritura completa del antiguo plugin de noodleboy347/daneleo. Funciona como un sistema **VIP**:

- da ventajas de juego y cosméticas a miembros, a jugadores en prueba o a quien tú elijas;
- puede activar una **economía de puntos** opcional, con tienda, alquiler de ventajas, pruebas de pago y regalos;
- permite ajustar todo por clase y prohibir ventajas en mapas concretos.

El repositorio original es `daneleo35/PremiumMod---TF2`, y sus guías están en la wiki de ese repositorio. Este repositorio es nuestra copia.

### Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `scripting/premium.sp` | Punto de entrada del plugin: eventos, estado del jugador y temporizador de 0,25 s. |
| `scripting/premium/*.inc` | 44 módulos: config, acceso, economía, edificios, vuelo, chat, menús, almacenamiento… |
| `configs/` | `premium_rebuilt.cfg` (variables), `premium_features.cfg`, `premium_shop.cfg`, `premium_rules.cfg`, perfiles y ejemplo de `databases.cfg`. |
| `translations/premium_rebuilt.phrases.txt` | Textos del plugin, **solo en inglés**. |
| `tests/` | Pruebas en SourcePawn (con pysmx) y en Python. |
| `build.py`, `tools/` | Compilación y empaquetado (**solo Windows**). |

### Dependencias

- **En el servidor:** SourceMod 1.12 y **TF2Attributes 1.7.5.1**, con su plugin y su gamedata. Es obligatoria: sin ella el plugin se detiene solo (`SetFailState`).
- **Para compilar:** `morecolors.inc` y `tf2attributes.inc`. Las descarga `tools/bootstrap.py`. More Colors queda dentro del `.smx`, así que no hace falta instalarla en el servidor.
- **Base de datos:** SQLite local por defecto (`storage-local`). Opcionalmente MySQL.

## 2. Quién recibe cada ventaja

1. **Membresía completa.** Da todas las ventajas y la etiqueta de chat. Se obtiene por cualquiera de estas vías:
   - flag de admin `premium_flags` (por defecto `o`, que es custom1) o el override `premium_access`;
   - membresía guardada en la base de datos con `sm_premadduser`;
   - prueba gratis activa (`!trial`);
   - prueba comprada con puntos.
2. **Ventajas sueltas.** No dan etiqueta. Hay cuatro fuentes:
   - ventajas públicas para todos, en la sección `Public` de `premium_features.cfg`;
   - ventajas por Steam ID, en la sección `Users`;
   - alquileres de la tienda;
   - overrides de admin `premium_feature_<clave>`.
3. **Filtros que se aplican siempre:**
   - `premium_enable` y la variable propia de cada ventaja;
   - `premium_gameplay_teams`, que solo limita las ventajas de juego;
   - reglas por clase;
   - prohibiciones por mapa, que tienen la última palabra.

**Orden de prioridad de un valor:** variable global → perfil (si se ejecuta al final) → regla de la clase → prohibición del mapa (gana siempre).

**Atención:** si defines un override `premium_feature_<x>` con una flag, quien no tenga esa flag **pierde** la ventaja aunque sea Premium.

### Las 29 claves de ventaja

- **De juego (23):** `speed`, `gravity`, `health`, `ammo`, `kill_health`, `assist_health`, `respawn`, `bhop`, `doublejump`, `flight`, `airblast`, `swap`, `teleport`, `metal`, `sentry`, `dispenser`, `teleporter`, `balls`, `jarate`, `uber`, `cloak`, `deadringer`, `firearrows`.
- **Cosméticas (6):** `glow`, `color`, `dark`, `fov`, `celebration`, `fakekill`. No les afecta el filtro de equipo.
- **Solo para miembros:** la etiqueta de chat y el efecto al aparecer. No se pueden dar como ventaja suelta.

## 3. Variables (cvars)

Las 111 variables viven en `tf/cfg/sourcemod/premium_rebuilt.cfg`. El rango es el que impone el código: un valor fuera de rango se recorta al límite. Los valores por defecto que aparecen aquí se han sacado de `scripting/premium/config.inc`.

### 01 · Interruptores principales

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_enable` | `1` | 0 – 1 | Interruptor general del plugin. Al apagarlo se revierten todos los efectos. | todas |
| `premium_trial` | `1` | 0 – 1 | Prueba gratis (!trial). En 0 bloquea pruebas nuevas y activas sin borrar sus fechas. | membresía |
| `premium_points_enable` | `0` | 0 – 1 | Sistema de puntos completo. En 0 también suspende lo comprado (la caducidad sigue corriendo). | puntos |
| `premium_points_earning` | `1` | 0 – 1 | Ganar puntos por tiempo jugado. | puntos |
| `premium_points_shop` | `1` | 0 – 1 | Permitir compras nuevas en la tienda. | puntos |
| `premium_points_rentals` | `1` | 0 – 1 | Respetar las ventajas alquiladas con puntos. | puntos |
| `premium_points_trials` | `0` | 0 – 1 | Vender y respetar pruebas Premium compradas con puntos. | membresía |

### 02 · Acceso y pruebas gratis

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_flags` | `o` | texto | Flag de admin que da Premium (o = custom1). El override "premium_access" tiene prioridad. Vacío = custom1, no todos. | membresía |
| `premium_gameplay_teams` | `3` | 0 – 3 | Equipos con ventajas de JUEGO: 0 ninguno, 1 RED, 2 BLU, 3 ambos. No afecta a cosméticos. | ventajas de juego |
| `premium_trial_timelimit` | `900` | 1 – 86400 | Duración de la prueba gratis. 900 = 15 min. Corre también con el jugador desconectado. | membresía |
| `premium_trial_reminders` | `1` | 0 – 1 | Avisos a los 5 min, 1 min y 10 s del final de la prueba. | membresía |
| `premium_displaypremfeatures` | `1` | 0 – 1 | Mostrar el menú al activar la prueba gratis. | membresía |

### 03 · Puntos: cómo se ganan

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_points_interval_minutes` | `10` | 1 – 1440 | Minutos jugados necesarios por cada premio de puntos. | puntos |
| `premium_points_per_interval` | `5` | 1 – 1000000 | Puntos que se dan por cada intervalo completado. | puntos |
| `premium_points_cap` | `1000000` | 1 – 1000000000 | Tope de saldo para ingresos nuevos. Bajarlo no quita puntos ya ganados. | puntos |
| `premium_points_min_players` | `1` | 1 – 100 | Humanos mínimos en equipos contados para empezar a ganar. | puntos |
| `premium_points_count_spectators` | `0` | 0 – 1 | Si los espectadores/sin equipo cuentan para ganar y para la población. | puntos |
| `premium_points_count_dead` | `1` | 0 – 1 | Si el tiempo muerto (en un equipo jugando) cuenta. | puntos |
| `premium_points_afk_seconds` | `0` | 0 – 3600 | Tras N segundos sin moverse/disparar/saltar se deja de ganar. 0 = filtro desactivado. | puntos |
| `premium_points_earn_notice` | `1` | 0 – 1 | Aviso privado en el chat al ganar puntos. | puntos |

### 04 · Puntos: tienda, alquileres y regalos

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_points_gifts` | `0` | 0 – 1 | Permitir comprar alquileres de ventajas para otro jugador conectado (no pruebas). | puntos |
| `premium_points_transfers` | `0` | 0 – 1 | Permitir regalar puntos propios a otro jugador conectado. | puntos |
| `premium_points_transfer_max` | `1000` | 1 – 1000000 | Máximo de puntos por regalo (mínimo 1). | puntos |
| `premium_points_transfer_daily` | `5000` | 0 – 1000000000 | Máximo de puntos enviados por Steam ID y día UTC. 0 = sin límite. | puntos |
| `premium_shop_specials` | `0` | 0 – 1 | Aplicar ventanas de disponibilidad y descuentos programados de premium_shop.cfg. | puntos |
| `premium_shop_pause_unavailable` | `1` | 0 – 1 | Bloquear compras/regalos de vuelo, airblast o teleport si el mapa actual los prohíbe. | puntos |
| `premium_points_trial_limit` | `1` | 0 – 10000 | Pruebas compradas por jugador, de por vida. 0 = sin límite. No afecta a la prueba gratis. | membresía |
| `premium_points_renewals` | `1` | 0 – 1 | Permitir extender un alquiler activo (las pruebas activas no se acumulan). | puntos |
| `premium_points_max_rental_days` | `365` | 1 – 365 | Tiempo máximo restante de un alquiler, sumando extensiones. | puntos |
| `premium_points_purchase_notice` | `1` | 0 – 1 | Recibo privado tras una compra. | puntos |
| `premium_points_expiry_notice` | `1` | 0 – 1 | Aviso privado cuando caduca un alquiler o una prueba. | puntos |

### 05 · Engineer

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_metal` | `200` | 0 – 2000 | Metal máximo y metal inicial al aparecer (200 = normal). No se recarga solo. 0 desactiva. | metal |
| `premium_sentry_limit` | `3` | 1 – 3 | Sentries totales por Engineer, incluida la normal. 1 = sin extras. Las extra quedan en nivel 1. | sentry |
| `premium_dispenser_limit` | `3` | 1 – 3 | Dispensadores totales por Engineer. Todo comparte 6 huecos. | dispenser |
| `premium_teleporter_entrance_limit` | `3` | 1 – 3 | Entradas de teleporter totales (cada extremo ocupa 1 de los 6 huecos). | teleporter |
| `premium_teleporter_exit_limit` | `3` | 1 – 3 | Salidas de teleporter totales. | teleporter |
| `premium_team_extra_dispensers` | `-1` | -1 – 128 | Dispensadores EXTRA por equipo. -1 = ilimitado, 0 = ninguno. | dispenser |
| `premium_team_extra_entrances` | `-1` | -1 – 128 | Entradas de teleporter EXTRA por equipo. -1 = ilimitado, 0 = ninguna. | teleporter |
| `premium_team_extra_exits` | `-1` | -1 – 128 | Salidas de teleporter EXTRA por equipo. -1 = ilimitado, 0 = ninguna. | teleporter |
| `premium_building_overview` | `1` | 0 – 1 | Menú !premium_buildings con vida, nivel y sappers de tus edificios (cualquier Engineer). | — |
| `premium_team_extra_sentries` | `4` | 0 – 32 | Sentries EXTRA por equipo (las normales no cuentan). 0 = ninguna. | sentry |
| `premium_engineer_hud` | `1` | 0 – 1 | Pequeño tooltip al apuntar a un edificio propio. | sentry / dispenser / teleporter |
| `premium_sentry_labels` | `1` | 0 – 1 | Indicar en el tooltip si la sentry es la principal o una extra. | sentry |

### 06 · Vida, munición y respawn

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_health_boost` | `15` | 0 – 500 | Vida máxima extra y vida al aparecer. 0 desactiva. | health |
| `premium_ammo_multiplier` | `1.25` | 1 – 10 | Multiplica munición de reserva y combustible del Pyro (no el cargador). 1 = normal. | ammo |
| `premium_healthbonus_kill` | `25` | 0 – 500 | Vida que se recibe por cada muerte real. 0 desactiva. | kill_health |
| `premium_healthbonus_assist` | `25` | 0 – 500 | Vida que se recibe por cada asistencia. 0 desactiva. | assist_health |
| `premium_reward_health_cap` | `1` | 1 – 2 | Tope de la vida de recompensa, en múltiplos de la vida máxima. 1 = sin sobrecuración. | kill_health / assist_health |
| `premium_instant_respawn` | `1` | 0 – 1 | Respawn en 1 segundo. No aplica en Arena, MvM, muerte súbita ni fin de ronda. | respawn |

### 07 · Movimiento y velocidad por clase

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_speed` | `1` | 0 – 1 | Activa los multiplicadores de velocidad por clase. | speed |
| `premium_speedmult_scout` | `1` | 1 – 2 | Velocidad del Scout. 1 = normal; no se puede bajar de 1. | speed |
| `premium_speedmult_sniper` | `1` | 1 – 2 | Velocidad del Sniper. | speed |
| `premium_speedmult_soldier` | `1` | 1 – 2 | Velocidad del Soldier. | speed |
| `premium_speedmult_demoman` | `1` | 1 – 2 | Velocidad del Demoman. | speed |
| `premium_speedmult_medic` | `1` | 1 – 2 | Velocidad del Medic. | speed |
| `premium_speedmult_heavy` | `1` | 1 – 2 | Velocidad del Heavy. | speed |
| `premium_speedmult_pyro` | `1` | 1 – 2 | Velocidad del Pyro. | speed |
| `premium_speedmult_spy` | `1` | 1 – 2 | Velocidad del Spy. | speed |
| `premium_speedmult_engineer` | `1` | 1 – 2 | Velocidad del Engineer. | speed |
| `premium_gravity_mult` | `0.75` | 0.1 – 2 | Gravedad del jugador. 1 = normal; menos de 1 = salta más alto. | gravity |
| `premium_bhop_enabled` | `1` | 0 – 1 | Bunnyhop y trimp manteniendo el salto. | bhop |
| `premium_bhop_increment` | `1.15` | 1 – 1.5 | Ganancia de velocidad horizontal por salto. | bhop |
| `premium_bhop_speed_cap` | `640` | 300 – 1000 | Velocidad horizontal máxima con bhop. | bhop |
| `premium_doublejump` | `0` | 0 – 1 | Un salto extra tras un trimp (requiere bhop/trimp). | doublejump |

### 08 · Pyro: vuelo y salto con airblast

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_pyrofly_enabled` | `1` | 0 – 1 | Vuelo del Pyro: saltar + disparo primario; WASD para dirigir. Respeta prohibiciones de mapa. | flight |
| `premium_pyrofly_speed` | `400` | 100 – 800 | Velocidad horizontal máxima del vuelo. | flight |
| `premium_pyrofly_lift` | `200` | 50 – 800 | Velocidad máxima de subida/bajada (se controla con la mira). | flight |
| `premium_pyrofly_acceleration` | `600` | 100 – 3000 | Aceleración al dirigir el vuelo. | flight |
| `premium_airblast_enabled` | `1` | 0 – 1 | Impulso al hacer airblast mirando hacia abajo. Bloqueado si el mapa prohíbe el vuelo. | airblast |
| `premium_airblast_force` | `400` | 0 – 1500 | Fuerza de retroceso en sentido contrario a la mira. | airblast |
| `premium_airblast_lift` | `350` | 0 – 1000 | Impulso mínimo hacia arriba por cada airblast. | airblast |
| `premium_airblast_speed_cap` | `900` | 100 – 2000 | Tope de velocidad añadida (no frena a quien ya va más rápido). | airblast |
| `premium_airblast_cooldown` | `0.75` | 0.1 – 10 | Espera mínima entre impulsos (el cooldown normal del arma sigue). | airblast |

### 09 · Spy, Scout, Sniper y Medic

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_cloak` | `1` | 0 – 1 | Activa los dos multiplicadores de duración de invisibilidad. | cloak / deadringer |
| `premium_cloak_multiplier` | `2` | 1 – 20 | Duración del reloj normal y Cloak and Dagger. 1 = normal. | cloak |
| `premium_deadringer_multiplier` | `2` | 1 – 20 | Duración de la invisibilidad del Dead Ringer. 1 = normal. | deadringer |
| `premium_deadringer` | `1` | 0 – 1 | SOLO avisa al atacante de que la muerte era fingida. No cambia la invisibilidad. | fakekill |
| `premium_stunballs` | `1` | 0 – 20 | Pelotas de reserva del Scout (Sandman/Wrap Assassin) al aparecer. | balls |
| `premium_jarates` | `1` | 0 – 20 | Frascos de reserva del Sniper (Jarate) al aparecer. | jarate |
| `premium_firearrows` | `1` | 0 – 1 | Flechas del Huntsman encendidas. | firearrows |
| `premium_ubercharge` | `1` | 0 – 100 | Carga mínima de Über del Medic al aparecer (0-100 %). | uber |

### 10 · Cambio de equipo y teleport

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_swapteams` | `1` | 0 – 1 | Permitir !swapteam (cambiar de equipo). | swap |
| `premium_swapteam_cooldown` | `60` | 0 – 600 | Espera entre cambios de equipo. | swap |
| `premium_swapteam_max_difference` | `1` | 0 – 32 | Diferencia máxima de jugadores que puede crear un cambio. 0 = sin límite. | swap |
| `premium_teleport_enable` | `1` | 0 – 1 | Permitir !save_loc / !load_loc (guardar y volver a una posición). | teleport |
| `premium_teleport_cooldown` | `5` | 1 – 60 | Espera mínima entre cargas de posición. | teleport |

### 11 · Chat y cosméticos

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_chat_tags` | `1` | 0 – 1 | Etiqueta automática en el chat para miembros y pruebas. | membresía |
| `premium_chat_tag` | `{green}[Premium]{default}` | texto | Etiqueta de chat de miembros. Ej: {gold}[VIP]{default} | membresía |
| `premium_trial_chat_tag` | `{lightgreen}[Trial]{default}` | texto | Etiqueta de chat de pruebas (gratis o compradas). | membresía |
| `premium_tag` | `{green}[{lightgreen}Premium{green}]{default}` | texto | Prefijo de los mensajes del sistema del plugin (máx. 63 caracteres). | — |
| `premium_tag_styles` | `7` | 0 – 7 | Estilos de etiqueta que puede elegir el jugador: suma 1 equipo + 2 dorado + 4 simple. 0 = solo tus colores. | membresía |
| `premium_glow` | `1` | 0 – 1 | Permitir el aura de partículas (!glow). Se oculta en Spies invisibles/disfrazados. | glow |
| `premium_glow_style` | `0` | 0 – 2 | Estilo del aura: 0 clásico, 1 de equipo, 2 sutil de equipo. | glow |
| `premium_personal_glow` | `1` | 0 – 1 | Permitir que cada jugador elija su estilo de aura. | glow |
| `premium_color` | `1` | 0 – 6 | Color del jugador: 0 apagado, 1 RGB libre (!colorme), 2 rojo, 3 azul, 4 amarillo, 5 cian, 6 morado. | color |
| `premium_dark` | `1` | 0 – 1 | Permitir tinte negro (!dark). No hace invisible. | dark |
| `premium_fov_enable` | `1` | 0 – 1 | Permitir y aplicar FOV personalizado (!premium_fov). | fov |
| `premium_fov_default` | `100` | 75 – 120 | FOV por defecto para quien tiene la ventaja (75-120). | fov |
| `premium_spawn_effect` | `0` | 0 – 1 | Efecto breve al aparecer, solo para miembros. | membresía |
| `premium_spawn_effect_style` | `0` | 0 – 1 | Estilo del efecto: 0 brillo de teletransporte, 1 chispas de crítico. | membresía |
| `premium_spawn_effect_seconds` | `1.5` | 0.25 – 5 | Duración del efecto al aparecer. | membresía |
| `premium_spawn_effect_budget` | `8` | 0 – 32 | Máximo de efectos de aparición simultáneos. | membresía |
| `premium_round_celebration` | `1` | 0 – 1 | Partículas para el equipo ganador al final de la ronda. | celebration |
| `premium_round_celebration_seconds` | `2` | 0.5 – 5 | Duración de la celebración. | celebration |
| `premium_round_celebration_budget` | `8` | 0 – 16 | Máximo de efectos de celebración simultáneos. | celebration |

### 12 · Anuncios

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_advertisement_enable` | `1` | 0 – 1 | Anuncio periódico en el chat sobre Premium y la prueba. | — |
| `premium_advertisement_interval` | `300` | 30 – 86400 | Segundos entre anuncios. | — |
| `premium_welcome_message` | `1` | 0 – 1 | Mensaje privado de bienvenida a miembros y pruebas. | — |
| `premium_premiumjoin_announce` | `0` | 0 – 1 | Anuncio público cuando entra un miembro (apagado por privacidad). | — |

### 13 · Almacenamiento (avanzado)

| Variable | Defecto | Rango | Para qué sirve | Ventaja |
|---|---|---|---|---|
| `premium_use_mysql` | `0` | 0 – 1 | 0 = SQLite local (storage-local). 1 = usar la entrada de databases.cfg indicada abajo. | — |
| `premium_database` | `premium` | texto | Nombre de la entrada en databases.cfg (solo si premium_use_mysql = 1). | — |

Hay dos variables más que no aparecen en el cfg:
- `premium_version`: solo informativa.
- `premium_clip_multiplier`: un alias antiguo que se mantiene sincronizado con `premium_ammo_multiplier`.

## 4. Otros archivos de configuración

### `premium_features.cfg`
- La sección `Public` tiene las 29 claves con valor 0 o 1. Un 1 da esa ventaja gratis a todos.
- La sección `Users` tiene bloques por Steam ID (Steam2, Steam3 o Steam64) con las claves que quieras. Admite hasta 1024 usuarios.
- Se recarga con `sm_premium_features_reload`. Si el archivo es inválido, se desactivan las ventajas que da este archivo, pero las membresías siguen.

### `premium_shop.cfg`
Cada oferta lleva los campos `enabled`, `name`, `feature` (una clave de ventaja, o `trial` para Premium completo), `price`, `duration` y `unit` (`minutes`, `hours` o `days`).

Con `premium_shop_specials 1` también admite `available_from`, `available_until`, `sale_from`, `sale_until` y `discount_percent`, en hora Unix UTC. Trae 4 ofertas de ejemplo: glow 1 h por 10 puntos, airblast 1 h por 10, munición 1 día por 50 y prueba Premium 1 h por 30.

### `premium_rules.cfg`
- **Por clase:** `ammo_multiplier`, `speed_multiplier`, `gravity_multiplier`, `bhop`, `bhop_gain`, `bhop_cap`, `doublejump`, `flight`, `airblast`, `flight_speed`, `flight_lift`, `flight_acceleration` y `teleport`. En los números, 0 significa heredar el valor global; en los interruptores, -1.
- **Por mapa:** nombre exacto o prefijo con `*` (por ejemplo `jump_*`), con `flight 0` y/o `teleport 0`. Prohibir el vuelo también bloquea el airblast.
- **Si el archivo es inválido o falta, el vuelo y el teleport quedan bloqueados.**

### Perfiles (`premium_profiles/`)
| Perfil | Idea |
|---|---|
| `cosmetic` | Solo cosméticos: `premium_gameplay_teams 0`, sin bhop, vuelo ni teleport, 1 sentry. |
| `balanced` | Ventajas suaves: sin vida ni munición extra, invisibilidad ×1.5, 300 de metal, 2 sentries. |
| `fun` | Todo al máximo: velocidad ×1.2, invisibilidad ×5, 600 de metal, 8 sentries extra por equipo. |

Para dejar uno fijo, se añade `exec sourcemod/premium_profiles/<perfil>.cfg` al **final** del cfg principal. Para cambiarlo en partida se usa `sm_premium_profile <perfil> [next|now]`.

## 5. Comandos

**Jugadores:**
- `!premium` (menú), `!premium_status`, `!trial`, `!premium_features`, `!premium_options`, `!premium_benefits`
- `!glow`, `!colorme`, `!dark`, `!premium_fov`
- `!swapteam`, `!premium_swapstatus`, `!save_loc` / `!load_loc`
- `!points` / `!shop`, `!premium_gift`, `!premium_giftpoints`, `!premium_buildings`

**Admin** (todos requieren la flag **root `z`**):
- `sm_premium_admin`, `sm_premadduser`, `sm_premremuser`, `sm_createtrial`, `sm_resettrial`
- `sm_premium_feature`, `sm_premium_feature_public`, `sm_premium_points_adjust`
- `sm_premium_features_reload`, `sm_premium_rules_reload`, `sm_premium_shop_reload`
- `sm_premium_profile`, `sm_prem_reload`, `sm_premium_database_create`, `sm_premium_import_legacy`, `sm_premium_diagnostics`

La lista completa, con su uso, está en la hoja "Comandos" del Excel.

## 6. Base de datos

- **Tablas** (se crean solas): `premium_v3_members`, `premium_v3_trials`, `premium_v3_wallets` (puntos), `premium_v3_rentals` y `premium_v3_receipts`.
- **Cola de operaciones de puntos:** `addons/sourcemod/data/premium_points_outbox.cfg`. Hay que hacer copia de seguridad de este archivo junto con la base de datos.
- **Antes de cambiar `premium_use_mysql` o `premium_database`**, deja que se completen las compras pendientes.
- `sm_premium_import_legacy` importa los miembros de la tabla `premium` del plugin antiguo.

## 7. Dónde va cada archivo en el servidor (dentro de `tf/`)

```
addons/sourcemod/plugins/premium.smx
addons/sourcemod/translations/premium_rebuilt.phrases.txt
addons/sourcemod/configs/premium_features.cfg
addons/sourcemod/configs/premium_shop.cfg
addons/sourcemod/configs/premium_rules.cfg
cfg/sourcemod/premium_rebuilt.cfg
cfg/sourcemod/premium_profiles/cosmetic.cfg | balanced.cfg | fun.cfg
```

TF2Attributes se instala aparte (`.smx` y gamedata). Al actualizar el plugin, hay que conservar el cfg y los datos de jugadores.

## 8. Antes de hacer cambios

1. **`configs/premium_rebuilt.cfg` y `scripting/premium/ui_settings_data.inc` se generan a partir del código.**
   - Para cambiar valores por defecto en el repositorio hay que editar `scripting/premium/config.inc` (valor y rango) y `tools/config_layout.py` (orden y comentario), porque `build.py` sobrescribe el cfg.
   - A 30-11-2026 ambos coinciden con el código.
   - Para el servidor basta con editar el cfg allí.
2. **`build.py` solo funciona en Windows**, porque usa `spcomp64.exe` y el SourceMod de Windows. El `.smx` que produce sirve para Linux y Windows. Compilar en Linux requiere adaptar el script o usar `spcomp` de Linux.
3. **Los textos están solo en inglés** (`"en"`), y varios mensajes de admin están escritos directamente en el código. Para un servidor en español habría que añadir traducciones `"es"` y cambiar esas cadenas.
4. **Por defecto el plugin viene muy generoso:**
   - prueba gratis de 15 min activada;
   - gravedad 0.75, +15 de vida y munición ×1.25;
   - respawn instantáneo, bhop, vuelo del Pyro y airblast activados;
   - 3 sentries.

   Los puntos vienen desactivados.
5. **Los perfiles son de una versión anterior (rc13).** No incluyen las variables nuevas (efecto al aparecer y topes por equipo de dispensadores y teleporters), que conservan el valor del cfg principal.
6. **Los rangos son rígidos.** Por ejemplo, la velocidad no puede bajar de 1.0, cada tipo de edificio admite como máximo 3 y hay 6 huecos de edificio por Engineer.
7. **El menú `sm_premium_admin` puede guardar ajustes** reescribiendo `cfg/sourcemod/premium_rebuilt.cfg`. Deja una copia en `.menu-bak`.
