# Cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/); versiones según
[SemVer](https://semver.org/lang/es/). Cada versión publicada tiene su etiqueta `vX.Y.Z` y su
release en GitHub; desde la 0.1.4, también su paquete en PyPI. Las versiones anteriores a la
0.1.2 no tienen etiqueta: se publicaron solo en la rama principal.

## [Sin publicar]

### Interno
- CI: comprobación de tipos con mypy y cobertura mínima en todos los jobs de tests.

## [0.1.4] — 2026-12-02

### Añadido
- Publicado en PyPI: `pipx install depexplain` o `pip install depexplain`.
- Política de seguridad (`SECURITY.md`) con aviso privado de vulnerabilidades.

### Interno
- Licencia declarada en formato SPDX y CI con Python 3.15.
- El CI mide la cobertura de tests (ramas incluidas) y exige un mínimo; permisos mínimos del token.

## [0.1.3] — 2026-11-30

### Añadido
- Opción `--version`.

## [0.1.2] — 2026-11-30

### Añadido
- Captura de la salida en el README.

### Corregido
- Las dependencias con un marcador de entorno que no aplica (`sys_platform`, `python_version`)
  ya no salen como «falta».
- Un mismo paquete declarado dos veces se une en una sola entrada.

## 0.1.1 — 2026-11-04

### Añadido
- Módulos retirados de la biblioteca estándar (`distutils`, `imp`… en 3.12; `imghdr`, `cgi`,
  `telnetlib`… en 3.13), con su sustituto.
- Módulos estándar que faltan porque Python se compiló sin la librería del sistema (`_ctypes`,
  `sqlite3`, `tkinter`, `ssl`…), con el paquete que hace falta.
- `pkg_resources` → `setuptools` y más nombres de import distintos del paquete.

### Cambiado
- El proyecto pasa a llamarse depexplain (antes envdoctor, nombre ya usado por otro proyecto).

### Corregido
- Para un módulo no declarado se recomendaba el nombre del import («añade `yaml`»); ahora se da
  el nombre en PyPI (`PyYAML`, igual con `cv2`, `sklearn`, `PIL`…) y se avisa cuando no coincide.

## 0.1.0 — 2026-07-25

### Añadido
- Primera versión: traduce un `ImportError`/`ModuleNotFoundError` a un diagnóstico: qué hay
  instalado, qué pide el proyecto (`requirements.txt` o `pyproject.toml`) y la orden exacta para
  arreglarlo. Las dependencias opcionales (dev/test) no cuentan como obligatorias.

[Sin publicar]: https://github.com/jl-segurayuste/depexplain/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/jl-segurayuste/depexplain/releases/tag/v0.1.4
[0.1.3]: https://github.com/jl-segurayuste/depexplain/releases/tag/v0.1.3
[0.1.2]: https://github.com/jl-segurayuste/depexplain/releases/tag/v0.1.2
