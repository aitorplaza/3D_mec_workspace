# TODO

Pendientes identificados para `pylib3d-mec-ginac`, `lib_3d_mec_ginac` y el workspace:

- [x] **Ramas y `feature/pyqt-ide`**
  - Decidido mantener `feature/pyqt-ide` (IDE en PyQt5) aparte por ahora como rama experimental.
  - ~~En GitHub, cambiar la rama por defecto de `lib_3d_mec_ginac` a `main` (`origin/HEAD` ya apunta a `origin/main`).~~ ✅

- [x] **Robustez de `new_base(...)` y `v.base = ...`**
  - `new_base` ahora muestra un `TypeError` claro si se le pasa una tupla/lista como `rotation_angle` (ej. el retorno de `new_coord(...)`).
  - `@base.setter` en `pylib3d-mec-ginac/src/core/pyx/classes/object.pyx` ahora lanza `AttributeError` (solo lectura) indicando usar `obj.in_base(new_base)`.

- [x] **Dependencia de `openscad` en ejemplos 3D**
  - `src/drawing/scad.py` ahora comprueba con `shutil.which` si `openscad` está en el `PATH` antes de lanzar el hilo, emite un `UserWarning` claro, dispara `stl_model_loading_failed` y captura también `FileNotFoundError`.

- [x] **Símbolos por defecto adicionales**
  - Decidido mantener `t` (tiempo) accesible únicamente vía `get_time()` para evitar colisiones con variables comunes de usuario (ej. `t = np.linspace(...)`).
