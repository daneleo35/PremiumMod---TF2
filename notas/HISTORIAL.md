# Historial de sesiones — TF2 Premium Server

Una entrada por sesión de chat, la más reciente al final.

## 30-11-2026 — Estudio inicial del repositorio

**Qué se pidió:**
1. Un estudio y resumen de lo que hace el repositorio, centrado en las variables y para qué sirven, como base para cambiarlas y subir el plugin a un servidor privado de TF2.
2. Un `.md` con el estudio, un Excel con las variables y guardar la memoria del proyecto.
3. Guardar chats, archivos y memoria en el Project de claude.ai "tf2 premium server".

**Qué se hizo:**
- Se leyó todo el plugin (`premium.sp` + 44 módulos), los configs, los perfiles, `build.py` y las herramientas.
- Se catalogaron las **111 variables** con su valor por defecto y rango, sacados de `scripting/premium/config.inc`.
- Se comprobó que `configs/premium_rebuilt.cfg` y `ui_settings_data.inc` están sincronizados con el código.
- Se crearon estos archivos:
  - `notas/ESTUDIO_PREMIUM_MOD.md`: el estudio completo.
  - `notas/variables_premium_mod.xlsx`: hojas Leeme, Variables, Claves de ventaja, Reglas por clase, Tienda, Comandos y Archivos en el servidor. La columna "Estado" marca "Cambia", "Sin cambio" o "Fuera de rango".
  - `CLAUDE.md`: memoria del proyecto para futuras sesiones de Claude Code.
  - Este historial.

**Conclusiones principales:**
- **Acceso:** el plugin da ventajas por membresía (flag `o`, base de datos, prueba gratis o prueba comprada) o como ventajas sueltas (públicas, por Steam ID, alquiladas u overrides). Las filtran el equipo, las reglas por clase y las prohibiciones por mapa.
- **Valores por defecto generosos:** prueba gratis de 15 min, gravedad 0.75, +15 de vida, munición ×1.25, respawn instantáneo, bhop, vuelo del Pyro y airblast. Puntos desactivados.
- **Riesgos para el servidor:**
  - textos solo en inglés;
  - la compilación solo funciona en Windows;
  - el cfg principal se genera desde `config.inc`;
  - TF2Attributes es obligatorio.

**Sobre el Project de claude.ai:** Claude Code no puede escribir en Projects de claude.ai. Hay que subir los archivos de `notas/` y `CLAUDE.md` al conocimiento del Project, o conectar el repositorio de GitHub desde el Project. Los chats se mueven al Project desde la interfaz de claude.ai.

**Pendiente para la próxima sesión:**
- Rellenar en el Excel los valores deseados (columna amarilla).
- Confirmar los datos del servidor: sistema operativo, versión de SourceMod, SQLite o MySQL, idioma y admins.
- Decidir si traducimos los mensajes al español.
- Decidir cómo compilar (Windows o adaptar a Linux).
