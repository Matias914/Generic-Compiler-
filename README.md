# Compilador [gc] — Entrega TP1 & TP2

> 📢 **Nota de la Entrega:** Esta rama contiene el código fuente correspondiente a la **Etapa 1 (Analizador Léxico - TP1)** y **Etapa 2 (Analizador Sintáctico y Semántico - TP2)** para la materia Compiladores e Intérpretes. El sistema procesa el código fuente, construye las tablas de símbolos/literales, valida la sintaxis/semántica y genera los reportes de compilación correspondientes.

---

## Requisitos Previos 📋

Para compilar y ejecutar este proyecto de manera consistente y sin conflictos de dependencias, el único requisito es tener **Docker** instalado y ejecutándose en tu sistema.

---

## Crear la Imagen de Docker

Antes de compilar, se debe construir la imagen de desarrollo utilizando el `Dockerfile` provisto en la raíz del proyecto.

Ejecuta el siguiente comando en tu terminal:
```bash
docker build -t gc-build-env .
```

---

## Compilación 🛠

El proceso de construcción genera dos ejecutables principales: `gc` (el compilador/analizador) y `gc_tests` (la suite de pruebas). Ejecuta el comando correspondiente a tu entorno en la raíz del proyecto:

#### Para Linux / macOS:
```bash
sudo docker run --rm \
  -v "$(pwd)":/generic_compiler \
  -w /generic_compiler gc-build-env \
  bash -c "set -e && mkdir -p /tmp/build && cd /tmp/build && cmake /generic_compiler && make && mkdir -p /generic_compiler/bin && cp gc /generic_compiler/bin/ && cp gc_tests /generic_compiler/bin/"
```

#### Para Windows (PowerShell):
```powershell
docker run --rm -v "${PWD}:/generic_compiler" gc-build-env bash -c "set -e && mkdir -p /tmp/build && cd /tmp/build && cmake -DCMAKE_TOOLCHAIN_FILE=/generic_compiler/windows-toolchain.cmake /generic_compiler && make && mkdir -p /generic_compiler/bin && cp gc.exe /generic_compiler/bin/ && cp gc_tests.exe /generic_compiler/bin/"
```

#### Para Windows (Git Bash):
```bash
docker run --rm -v "/$(pwd):/generic_compiler" gc-build-env bash -c "set -e && mkdir -p /tmp/build && cd /tmp/build && cmake -DCMAKE_TOOLCHAIN_FILE=/generic_compiler/windows-toolchain.cmake /generic_compiler && make && mkdir -p /generic_compiler/bin && cp gc.exe /generic_compiler/bin/ && cp gc_tests.exe /generic_compiler/bin/"
```

Los ejecutables compilados se depositarán automáticamente en la carpeta `./bin/` en la raíz del proyecto.

---

## Uso y Verificación ▶

### 1. Ejecutar el Analizador (`gc`)

El ejecutable principal permite procesar un archivo de texto con código fuente. Para verificar las etapas de los TPs, se debe utilizar el flag `-v` para volcar los reportes del análisis léxico y sintáctico.

**Sintaxis:**
```bash
./bin/gc <ruta_al_archivo_fuente> [-v <ruta_al_archivo_log>]
```

* **`-v <ruta>`**: Activa el modo detallado (*verbose*) y exporta el log del proceso. El archivo resultante incluirá los **Tokens identificados**, la **Tabla de Símbolos**, la **Tabla de Literales** y las **Estructuras Sintácticas** procesadas.

**Ejemplo de verificación:**
```bash
# Crear directorio de salidas y ejecutar el análisis con reporte detallado
mkdir -p outputs
./bin/gc examples/program001.txt -v outputs/compilation.log
```

### 2. Ejecutar la Suite de Tests (`gc_tests`)

Para asegurar que todos los componentes lógicos del lexer, el parser y los checkers semánticos pasen las pruebas automáticas unitarias y de integración de la cátedra:

```bash
# Ejecuta los tests unitarios e integrados mapeando el proyecto actual
./bin/gc_tests --input=. --verbose=outputs
```
Los reportes individuales de éxito o falla de los componentes se guardarán detallados en la carpeta `outputs/`.
