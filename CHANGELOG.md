# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **cabeceras**: resolver structs con macros compuestas mediante DWARF de brett (`e71073a`)
- **abi**: tamaños y alineaciones por ABI desde brett y --abi (Ola 28) (`1a5814c`)
- **inspect**: truncamiento, desalineación, relleno con basura y cadenas sin terminador (Ola 18, QoL #548, #554) (`6ba1250`)
- **binarios**: kane diff campo por campo y layout tomado de brett (QoL #554) (`287d4c6`)
- **bits**: representación de bits de valores de C (revisión 05 §3) (`41069fe`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`300f2e4`)

### Documentación

- **readme**: actualizar información de contacto (`a86bbb7`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`a0b1060`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`4295aef`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`7588433`)

### Mantenimiento

- **test**: instalar gdb para resolver DWARF de macros en brett (`2925270`)
- **deps**: actualizar pines de dependencias con yutani en INGCOM-UNRN (`d8e89a8`)
- **workflows**: actualizar actions a versiones con Node.js 24 (`7f313d0`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`71aae09`)
- **deps**: actualizar URL de yutani a INGCOM-UNRN (`3bfdef7`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`0ca919e`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`c0e5c1b`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`480fd11`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`9d37393`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`40317fb`)

## [Sin publicar]

### Agregado

- `--abi` en `inspect`, `diff` y la sección para dredd: el tamaño y la alineación de cada tipo salen de la tabla por ABI de brett (`x86_64`, `x86_64-windows`, `i386`, `aarch64`, `riscv64`); el reporte JSON informa la ABI (Ola 28, QoL #81).

### Cambiado

- `TYPE_MAP` ya no tiene tamaños: sólo el formato de `struct` (con o sin signo); el ancho de los enteros sale del tamaño en la ABI. La alineación ya no se supone igual al tamaño (`double` en i386).
- brett fijado en `044dfa4` (publicado, con `ABIS`).

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`7da1593`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`67eed9f`)
- incorporar manual de uso integral y referencia tecnica (kane) (`ee58c59`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`886d4d2`)
