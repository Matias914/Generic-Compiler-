# Compilador [gc] — Entrega TP3 & TP4 (Final)

> 📢 **Nota de la Entrega:** Esta rama contiene la entrega final y consolidada del compilador, correspondiente a la **Etapa 3 (Generación de Código Intermedio - Triplas)** y la **Etapa 4 (Generación de Código Objeto - WebAssembly Text Format)**. El sistema realiza el pipeline completo: desde el análisis léxico hasta la generación de archivos `.wat` y su posterior ensamblado automático a binarios `.wasm`.

![Demo del Compilador](docs/demo.gif)

---

## Características ✨

* **C++ Moderno:** Construido usando características de C++17, incluyendo `<filesystem>` para gestión de rutas multiplataforma.
* **Código Intermedio (IR):** Optimización y representación basada en **Triplas** antes de la traducción final.
* **Target WebAssembly:** Genera código intermedio `.wat` legible por humanos y totalmente estructurado.
* **Ensamblado Automático:** El compilador detecta si `wat2wasm` (del kit WABT) está instalado en el entorno para empaquetar el binario `.wasm` de forma transparente.
* **CLI Flexible:** Interfaz de línea de comandos robusta con flags específicos (`-i`, `-o`, `-r`, `-v`) para control de flujo y reportes.
* **Entorno de Ejecución (Runtime):** Incluye un host web simple en HTML/JS para instanciar, ejecutar y visualizar los resultados del binario en cualquier navegador moderno.

---

## Requisitos Previos 📋

1. **Docker:** Es el único requisito obligatorio para compilar el entorno de desarrollo y los binarios principales.
2. **WABT (Opcional):** Para que el compilador emita el archivo binario `.wasm` fuera del contenedor de Docker, se requiere la herramienta nativa `wat2wasm` instalada en el sistema (`sudo pacman -S wabt`, `brew install wabt` o equivalente).

---

## Crear la Imagen de Docker

El proyecto utiliza Docker para garantizar un entorno de compilación unificado y limpio de dependencias de compiladores locales.

Ejecuta el siguiente comando en la raíz del proyecto (donde está el `Dockerfile`):
```bash
docker build -t gc-build-env .
```

---

## Compilación 🛠

Ejecuta el comando correspondiente a tu sistema operativo en la raíz del proyecto para compilar los ejecutables nativos (`gc` y `gc_tests`) dentro de la carpeta `./bin/`:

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

---

## Uso ▶

### 1. Ejecutar el Compilador (`gc`)

El compilador utiliza flags explícitos para configurar las entradas, salidas y reportes del backend de compilación.

**Sintaxis:**
```bash
./bin/gc -i <entrada> [opciones]
```

**Opciones Disponibles:**
| Flag | Opción Completa | Descripción |
| :--- | :--- | :--- |
| `-i` | `--input` | Ruta al archivo de código fuente de alto nivel. |
| `-o` | `--output` | Ruta para el archivo de salida `.wat`. Por defecto usa el nombre de entrada. |
| `-r` | `--report` | Ruta para guardar el log de estructura (Tokens, AST, Triplas, Tabla de Símbolos). |
| `-v` | `--verbose` | Muestra la salida detallada de la traducción en la consola de comandos. |
| `-h` | `--help` | Muestra el menú de ayuda. |

**Ejemplo completo para pruebas de la cátedra:**
```bash
# Compilación exhaustiva con generación de reporte interno de Triplas y AST
mkdir -p outputs
./bin/gc -i examples/program002.txt -o outputs/programa.wat -r outputs/reporte_etapas.log -v
```

> ⚠️ **Nota:** Si la consola muestra el aviso `[Warning] Local 'wat2wasm' not found`, significa que el código de WebAssembly textual (`.wat`) se generó perfectamente, pero requieres instalar el toolkit **WABT** localmente para empaquetarlo a binario `.wasm`.

### 2. Ejecutar la Suite de Tests (`gc_tests`)

Para correr las baterías de pruebas automatizadas que validan la correcta generación del set de instrucciones:
```bash
./bin/gc_tests --input=. --verbose=outputs
```

---

## Ejecución en Navegador (Runtime) 🚀

El repositorio incluye la infraestructura necesaria para instanciar el bytecode de WebAssembly generado por tu compilador.

1. **Inicia un servidor web local** en la raíz del proyecto para evitar bloqueos de CORS:
   ```bash
   python3 -m http.server 8000
   ```

2. **Abre tu navegador** e ingresa a la interfaz gráfica pasando tu binario como parámetro en la Query String:
   `http://localhost:8000/runtime/index.html?file=../outputs/programa.wasm`

   *(Verifica que la ruta relativa en el parámetro `file=` coincida con el directorio donde guardaste tu archivo `.wasm` compilado).*
