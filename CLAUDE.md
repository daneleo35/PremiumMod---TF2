# Memoria del proyecto: TF2 Premium Server

Claude Code carga este archivo al empezar cada sesión. Responde siempre **en español**.

## Objetivo
Adaptar **Premium Mod 3.0.0-rc21** (plugin de SourceMod para TF2) y subirlo a un **servidor privado de Team Fortress 2**. El plan es:
1. Estudiar el plugin y sus variables (hecho el 30-11-2026).
2. Decidir qué valores cambiar.
3. Aplicar los cambios.
4. Compilar.
5. Instalar en el servidor.

## Dónde está cada cosa
- `notas/ESTUDIO_PREMIUM_MOD.md`: estudio completo (qué hace, acceso, las 111 variables, archivos, comandos y precauciones).
- `notas/variables_premium_mod.xlsx`: las 111 variables con columnas "Valor para mi servidor" y "Notas" para rellenar. Si una celda de esas columnas tiene un valor, esa es la decisión tomada.
- `notas/HISTORIAL.md`: resumen de cada sesión de chat (qué se pidió, qué se hizo, qué queda pendiente). **Añade una entrada al final de cada sesión.**

## Mapa del código
- `scripting/premium.sp` es la entrada del plugin. `scripting/premium/*.inc` contiene 44 módulos.
- `scripting/premium/config.inc` es la **fuente de verdad de las variables**: nombre, valor por defecto, mínimo y máximo.
- `tools/config_layout.py` define el orden y los comentarios del cfg.
- `build.py` **genera** `configs/premium_rebuilt.cfg`. `tools/prepare_ui.py` genera `scripting/premium/ui_settings_data.inc`. No edites esos dos a mano: cambia `config.inc` y `config_layout.py`.
- Archivos de configuración del servidor:
  - `configs/premium_features.cfg`: ventajas gratis o por Steam ID.
  - `configs/premium_shop.cfg`: tienda de puntos.
  - `configs/premium_rules.cfg`: reglas por clase y por mapa.
  - `configs/premium_profiles/`: perfiles cosmetic, balanced y fun.
- `translations/premium_rebuilt.phrases.txt` está solo en inglés.

## Precauciones
- `build.py` y `tools/bootstrap.py` solo funcionan en **Windows** (`spcomp64.exe`). En Linux hay que adaptarlos o compilar con el `spcomp` de Linux.
- La dependencia **TF2Attributes 1.7.5.1** es obligatoria en el servidor; sin ella el plugin se detiene.
- Los rangos de `config.inc` son estrictos: un valor fuera de rango se recorta.
- Los comandos de admin requieren la flag root `z`. El acceso Premium por flag usa `premium_flags` (`o` = custom1).
- Ramas: desarrollar en la rama indicada por la sesión. No hacer push a `main` sin permiso.

## Preferencias del usuario
- En los Excel generados, el autor debe ser **"Claudio Silva"** (no "openpyxl").
- Guardar las notas y archivos del proyecto en `notas/`. El usuario también tiene un Project en claude.ai llamado "tf2 premium server". Claude Code no puede escribir en él directamente: el usuario sube allí los archivos de `notas/` o conecta el repositorio de GitHub.

## Datos del servidor aún sin confirmar
Sistema operativo del servidor, versión de SourceMod instalada, si se usará MySQL o SQLite, idioma de los mensajes (¿traducir al español?), y quién será admin o Premium.
