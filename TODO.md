# TODO

Pendientes identificados para `pylib3d-mec-ginac`, `lib_3d_mec_ginac` y el workspace:

- [ ] **Ramas y `feature/pyqt-ide`**
  - Decidir si fusionar la rama `feature/pyqt-ide` (IDE en PyQt5) en `master` o dejarla aparte como experimento.
  - En GitHub, cambiar la rama por defecto de `lib_3d_mec_ginac` a `main` (`origin/HEAD` sigue apuntando a `origin/master`).

- [ ] **Robustez de `new_base(...)` y `v.base = ...`**
  - Hacer que `new_base` acepte directamente tuplas devueltas por `new_coord(...)` (tomando `q[0]`) o muestre un mensaje de error claro.
  - Revisar `@base.setter` en `pylib3d-mec-ginac/src/core/pyx/classes/object.pyx`: actualmente llama a `self.in_base(x)` sin modificar `self` ni devolver el resultado, por lo que `v.base = 'xyz'` no tiene efecto.

- [ ] **Dependencia de `openscad` en ejemplos 3D**
  - Comprobar si `openscad` está disponible en el sistema antes de lanzar el subproceso y mostrar un aviso claro (o usar primitivas VTK) en lugar de fallar con `FileNotFoundError`.

- [ ] **Símbolos por defecto adicionales**
  - Valorar si conviene exportar `t` (tiempo) a nivel de módulo como ya se hizo con `xyz`, `O` y `abs`.
