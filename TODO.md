# TODO

Pendientes identificados para `pylib3d-mec-ginac`, `lib_3d_mec_ginac` y el workspace:

- [ ] **Ramas y `feature/pyqt-ide`**
  - Decidir si fusionar la rama `feature/pyqt-ide` (IDE en PyQt5) en `master` o dejarla aparte como experimento.
  - En GitHub, cambiar la rama por defecto de `lib_3d_mec_ginac` a `main` (`origin/HEAD` sigue apuntando a `origin/master`).

- [x] **Robustez de `new_base(...)` y `v.base = ...`**
  - `new_base` ahora muestra un `TypeError` claro si se le pasa una tupla/lista como `rotation_angle` (ej. el retorno de `new_coord(...)`).
  - `@base.setter` en `pylib3d-mec-ginac/src/core/pyx/classes/object.pyx` ahora lanza `AttributeError` (solo lectura) indicando usar `obj.in_base(new_base)`.

- [ ] **Dependencia de `openscad` en ejemplos 3D**
  - Comprobar si `openscad` está disponible en el sistema antes de lanzar el subproceso y mostrar un aviso claro (o usar primitivas VTK) en lugar de fallar con `FileNotFoundError`.

- [x] **Símbolos por defecto adicionales**
  - Decidido mantener `t` (tiempo) accesible únicamente vía `get_time()` para evitar colisiones con variables comunes de usuario (ej. `t = np.linspace(...)`).
