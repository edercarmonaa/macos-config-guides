---
title: "Inventario de infraestructura macOS desde Terminal"
date: "2026-12-09"
category: "Infraestructura"
summary: "Guía práctica para identificar el sistema operativo, arquitectura, procesador, memoria, almacenamiento y capacidades de virtualización de un host macOS antes de preparar un laboratorio empresarial WildFly."
tags:
  - macOS
  - Infraestructura
  - WildFly
  - Virtualización
  - Bash
  - Diagnóstico
draft: false
canonical_url: null
---

## Introducción

Antes de instalar un servidor de aplicaciones, preparar máquinas virtuales o configurar un entorno de desarrollo, es necesario conocer los recursos y las características del equipo anfitrión. Un inventario inicial permite identificar restricciones de arquitectura, estimar la capacidad disponible y establecer una línea base para futuros cambios.

Esta guía forma parte de **WildFly Enterprise Mastery**, como actividad de reconocimiento del Host 01. El procedimiento es de solo lectura, no requiere `sudo` ni instala software. Puede reutilizarse en otros proyectos de infraestructura macOS.

---

## Alcance

Se identifican la versión de macOS, el nombre del equipo, la arquitectura reportada, el kernel Darwin, el modelo, el procesador, los núcleos físicos y lógicos, la RAM instalada, el espacio del sistema de archivos y la disponibilidad de las API del hipervisor de Apple.

No se instala WildFly, Java, un hipervisor ni una máquina virtual. Tampoco se mide el rendimiento, se certifica compatibilidad de un producto concreto ni se audita la seguridad integral del equipo. Público objetivo: desarrolladores, administradores de sistemas e ingenieros de infraestructura con conocimientos básicos de Terminal.

**Estado de validación:** el bloque de origen fue proporcionado como procedimiento; no se recibieron resultados de una Mac real. Las salidas de esta guía son interpretaciones esperadas, no evidencias observadas.

---

## Fundamentos técnicos

macOS utiliza el kernel XNU y componentes de Darwin. El nombre comercial y la versión del producto no equivalen a la versión del kernel. Terminal proporciona una interfaz para ejecutar herramientas de línea de comandos; el intérprete de comandos organiza su ejecución y las tuberías permiten transferir datos entre procesos.

| Concepto | Interpretación |
|---|---|
| Host | Equipo anfitrión que ejecuta herramientas y eventualmente máquinas virtuales. |
| Guest | Sistema operativo invitado que se ejecuta en una máquina virtual. |
| Arquitectura | Conjunto de instrucciones de la CPU, por ejemplo ARM64 o x86-64. |
| Núcleo físico | Unidad de procesamiento física. |
| Núcleo lógico | Unidad de ejecución que el sistema operativo puede planificar. |
| RAM | Memoria instalada; no equivale a memoria libre. |
| Sistema de archivos | Organización lógica del almacenamiento montado. |
| Hipervisor | Componente que permite ejecutar máquinas virtuales mediante recursos virtualizados. |

Virtualizar y emular no son equivalentes: ejecutar un invitado de arquitectura diferente suele requerir emulación u otro mecanismo explícitamente compatible. Rosetta traduce aplicaciones Intel en Apple Silicon; no convierte por sí sola una máquina virtual x86-64 en una VM ARM64.

---

## Arquitectura del diagnóstico

```mermaid
flowchart TD
    A[Usuario en Terminal] --> B[Shell]
    B --> C[sw_vers y uname]
    B --> D[sysctl]
    B --> E[df]
    D --> F[awk: conversión de RAM]
    C --> G[Inventario de infraestructura]
    D --> G
    E --> G
    F --> G
    G --> H[Evaluación de compatibilidad y capacidad]
```

El shell ejecuta consultas al sistema operativo y a las interfaces de información del kernel. Los resultados se presentan en la consola para su interpretación. No hay conexiones de red ni cambios de configuración inherentes a estas consultas.

---

## Requisitos técnicos

| Componente | Versión o condición | Propósito | Requerido |
|---|---|---|---|
| macOS | Versión instalada; comprobar compatibilidad | Sistema anfitrión | Sí |
| Terminal | Aplicación incluida en macOS | Ejecutar comandos | Sí |
| Shell | zsh o Bash para el bloque inicial | Interpretar comandos | Sí |
| Bash | Compatible con Bash 3.2 o posterior para el script | Automatización opcional | No |
| sw_vers, hostname, uname, sysctl, awk, df | Herramientas del sistema | Inventario | Sí |
| system_profiler, diskutil | Herramientas del sistema | Verificación complementaria | No |
| Privilegios administrativos | No necesarios | Consultas de solo lectura | No |

---

## M00 — Preparación del entorno

### Objetivo

Abrir una sesión local y comprobar que las herramientas están disponibles.

### Procedimiento

Abre Spotlight con `Command + Espacio`, escribe Terminal y abre la aplicación. Ejecuta:

```bash
uname -s
command -v sw_vers hostname uname sysctl awk df
```

`uname -s` debe indicar `Darwin`. `command -v` permite localizar las herramientas utilizadas por el shell; se espera una ruta por herramienta. Si falta alguna, revisa el entorno y la variable `PATH` antes de instalar componentes.

### Criterio de aceptación

La sesión corresponde a macOS y las seis herramientas se encuentran disponibles. No es necesario elevar privilegios.

---

## M01 — Sistema operativo, hostname y kernel

### Objetivo

Identificar la plataforma y establecer una referencia para documentación y compatibilidad.

### Procedimiento

```bash
sw_vers
hostname
uname -m
uname -r
```

| Comando | Explicación | Resultado esperado |
|---|---|---|
| `sw_vers` | Consulta la identificación del producto macOS. | Nombre, versión y compilación; los campos pueden variar. |
| `hostname` | Consulta el nombre actual del host. | Nombre asignado al equipo. |
| `uname -m` | Consulta la arquitectura reportada al proceso. | `arm64` o `x86_64` en los equipos habituales. |
| `uname -r` | Consulta la versión de publicación del kernel Darwin. | Cadena de versión del kernel. |

La opción `-m` consulta el tipo de máquina y `-r` la versión del kernel. No se debe inferir la versión comercial de macOS únicamente a partir del kernel. El hostname tampoco identifica de manera inequívoca un activo y puede contener datos privados.

### Verificación y criterios de aceptación

Contrasta `sw_vers` con la información de Acerca de esta Mac. Registra la versión, compilación y kernel por separado. Sustituye el hostname real por `host-01` antes de publicar resultados.

---

## M02 — Arquitectura y hardware

### Objetivo

Identificar modelo, procesador y capacidad de procesamiento.

```bash
sysctl -n hw.model
sysctl -n machdep.cpu.brand_string
sysctl -n hw.physicalcpu
sysctl -n hw.logicalcpu
```

`sysctl` consulta parámetros del kernel. La opción `-n` omite el nombre de la clave y devuelve solamente su valor. Estas consultas no usan `-w` ni asignaciones de valores.

| Clave | Significado |
|---|---|
| `hw.model` | Identificador del modelo del equipo. |
| `machdep.cpu.brand_string` | Descripción del procesador, si la clave está disponible. |
| `hw.physicalcpu` | Número de núcleos físicos reportados. |
| `hw.logicalcpu` | Número de procesadores lógicos reportados. |

### Apple Silicon, Intel y Rosetta

| Característica | Intel | Apple Silicon |
|---|---|---|
| Arquitectura nativa habitual | x86_64 | arm64 |
| Invitado de arquitectura coincidente | x86-64 | ARM64 |
| Particularidad | Puede disponer de SMT según modelo | Puede combinar núcleos de rendimiento y eficiencia |

Una Terminal ejecutada bajo Rosetta puede informar `x86_64` en un equipo Apple Silicon. Complementa la consulta con:

```bash
sysctl -n hw.optional.arm64
sysctl -n sysctl.proc_translated
```

Un valor `1` para `hw.optional.arm64` indica disponibilidad de ARM64. Un valor `1` para `sysctl.proc_translated` identifica ejecución traducida; `0` indica ejecución nativa si la clave existe. Una clave ausente debe interpretarse según el contexto y no como un fallo de hardware. Apple documenta la detección de Rosetta mediante `sysctl.proc_translated`.

Como alternativa para confirmar el chip o procesador:

```bash
system_profiler SPHardwareDataType
```

Esta salida puede contener número de serie, UUID y otros identificadores: revísala localmente y no la publiques sin anonimizar.

### Criterios de aceptación

Registrar arquitectura nativa, arquitectura reportada, modelo, procesador y núcleos. Documentar claves no disponibles y resolver cualquier discrepancia antes de seleccionar imágenes de VM o binarios nativos.

---

## M03 — Memoria RAM

### Objetivo

Determinar la RAM instalada y expresar su tamaño con unidades correctas.

```bash
sysctl -n hw.memsize
sysctl -n hw.memsize | awk '{printf "%.2f GiB\n", $1/1073741824}'
```

`hw.memsize` devuelve bytes. La tubería `|` entrega la salida a `awk`; `$1` representa el primer campo, y `printf` formatea el resultado con dos decimales. Dividir por 1 073 741 824 (2 elevado a 30) produce GiB, no GB decimales. El bloque original empleaba el divisor binario con la etiqueta GB; se corrige la etiqueta para evitar ambigüedad.

Para obtener GB decimales:

```bash
sysctl -n hw.memsize | awk '{printf "%.2f GB\n", $1/1000000000}'
```

Ejemplo aritmético, no medición: 17 179 869 184 bytes equivalen a 16 GiB y aproximadamente 17.18 GB.

### Verificación

```bash
vm_stat
memory_pressure
```

Las consultas complementarias permiten observar estadísticas de memoria virtual y presión de memoria. No utilizar opciones que simulen presión. Una captura puntual no garantiza capacidad suficiente bajo carga sostenida.

### Criterios de aceptación

Registrar el tamaño instalado con su unidad y no confundirlo con RAM disponible para invitados o con el heap de la JVM.

---

## M04 — Almacenamiento

### Objetivo

Determinar el espacio reportado en el sistema de archivos raíz y verificar el volumen donde se guardarán las máquinas virtuales.

```bash
df -h /
df -h "$HOME"
```

`df` informa estadísticas de sistemas de archivos montados. La opción `-h` utiliza unidades legibles. `/` selecciona el sistema de archivos raíz y `$HOME` permite comprobar el correspondiente al directorio personal.

| Campo | Interpretación |
|---|---|
| Filesystem | Identificador del sistema de archivos. |
| Size | Capacidad reportada. |
| Used | Espacio utilizado. |
| Avail | Espacio disponible reportado. |
| Capacity | Porcentaje de utilización. |
| Mounted on | Punto de montaje. |

En APFS, varios volúmenes pueden compartir el espacio de un contenedor. En macOS moderno, el volumen de sistema y el de datos pueden diferir; `df -h /` no constituye un inventario de todo el disco físico. No sumes indiscriminadamente capacidades de volúmenes compartidos.

```bash
diskutil apfs list
```

Esta consulta complementaria permite examinar contenedores y volúmenes APFS. Si el destino de las VMs es otro disco, utiliza `df -h` con la ruta existente de ese destino. No publiques UUID ni nombres privados de volúmenes.

### Criterios de aceptación

Identificar el espacio disponible en la ubicación real de las VMs y reservar margen para imágenes, snapshots, registros y crecimiento. No establecer una capacidad mínima universal sin definir la carga del laboratorio.

---

## M05 — Capacidad de virtualización

### Objetivo

Comprobar si el sistema reporta disponibilidad de las API del hipervisor de Apple.

```bash
sysctl -n kern.hv_support
```

| Resultado | Interpretación | Acción |
|---|---|---|
| `1` | Disponibilidad reportada de Hypervisor Framework. | Verificar compatibilidad del producto y del invitado. |
| `0` | Disponibilidad no reportada como compatible. | Investigar el entorno y las restricciones de virtualización. |
| Error o clave ausente | Consulta inconclusa. | Revisar versión, plataforma y documentación. |

Apple identifica `kern.hv_support` como mecanismo de consulta de disponibilidad de las API de Hypervisor. El valor `1` no demuestra que un hipervisor de terceros esté instalado, que una VM pueda arrancar, que exista virtualización anidada ni que cualquier arquitectura invitada sea compatible.

```mermaid
flowchart TD
    A[Consultar kern.hv_support] --> B{Resultado}
    B -->|1| C[Verificar hipervisor y arquitectura invitada]
    B -->|0| D[Investigar restricciones]
    B -->|Error| E[Consulta inconclusa]
    C --> F[Prueba posterior de arranque de VM]
```

### Criterios de aceptación

Registrar el valor obtenido o el error exacto anonimizado. La prueba de arranque queda fuera del alcance y debe realizarse antes de declarar operativo el entorno virtualizado.

---

## M06 — Ejecución consolidada del inventario

### Objetivo

Reunir las consultas originales en una sola ejecución. El siguiente bloque conserva su organización y corrige únicamente la etiqueta de memoria.

```bash
echo "=== WILDFLY ENTERPRISE MASTERY ==="
echo "=== HOST 01 - INFRASTRUCTURE INVENTORY ==="

echo "=== SISTEMA OPERATIVO ==="
sw_vers
echo "=== HOSTNAME ==="
hostname
echo "=== ARQUITECTURA ==="
uname -m
echo "=== KERNEL ==="
uname -r
echo "=== MODELO DEL EQUIPO ==="
sysctl -n hw.model
echo "=== PROCESADOR ==="
sysctl -n machdep.cpu.brand_string
echo "=== CPU - NÚCLEOS FÍSICOS ==="
sysctl -n hw.physicalcpu
echo "=== CPU - NÚCLEOS LÓGICOS ==="
sysctl -n hw.logicalcpu
echo "=== MEMORIA RAM EN GiB ==="
sysctl -n hw.memsize | awk '{printf "%.2f GiB\n", $1/1073741824}'
echo "=== ALMACENAMIENTO ==="
df -h /
echo "=== VIRTUALIZACIÓN ==="
sysctl -n kern.hv_support
echo "=== FIN DEL DIAGNÓSTICO ==="
```

Copia el bloque en Terminal y revisa cada sección. `echo` muestra etiquetas, no verifica resultados. El mensaje final tampoco garantiza que todas las consultas hayan sido exitosas: el bloque original no comprueba códigos de salida y una tubería puede ocultar un error del primer comando. Para uso repetible se recomienda el script del siguiente módulo.

---

## M07 — Automatización del diagnóstico

### Objetivo

Generar un inventario reutilizable que detecte fallos y no muestre el hostname real por defecto.

### Estructura propuesta

```text
inventory/
├── scripts/
│   └── inventory-macos.sh
└── reports/
```

El directorio `scripts` contiene el procedimiento; `reports` permite guardar evidencias revisadas. La estructura es opcional y no requiere modificar directorios del sistema.

### Script: `inventory-macos.sh`

```bash
#!/bin/bash
set -euo pipefail
export LC_ALL=C

if [[ $# -ne 0 ]]; then
    printf 'Uso: bash inventory-macos.sh\n' >&2
    exit 64
fi

for tool in uname sw_vers sysctl awk df; do
    if ! command -v "$tool" >/dev/null 2>&1; then
        printf 'Dependencia ausente: %s\n' "$tool" >&2
        exit 69
    fi
done

if [[ $(uname -s) != Darwin ]]; then
    printf 'Este script requiere macOS.\n' >&2
    exit 69
fi

status=0
section() {
    local label=$1
    shift
    printf '\n=== %s ===\n' "$label"
    if ! "$@"; then
        printf 'Consulta fallida: %s\n' "$label" >&2
        status=1
    fi
}

optional_key() {
    local value
    if value=$(sysctl -n "$1" 2>/dev/null); then
        printf '%s\n' "$value"
    else
        printf 'NO DISPONIBLE O CONSULTA FALLIDA\n'
        status=1
    fi
}

memory_gib() {
    sysctl -n hw.memsize | awk '
        /^[0-9]+$/ && $1 > 0 { printf "%.2f GiB\n", $1/1073741824; ok=1 }
        END { if (!ok) exit 1 }
    '
}

printf '=== WILDFLY ENTERPRISE MASTERY ===\n'
printf '=== HOST 01 - INFRASTRUCTURE INVENTORY ===\n'
section 'SISTEMA OPERATIVO' sw_vers
printf '\n=== HOSTNAME (ANONIMIZADO) ===\nhost-01\n'
section 'ARQUITECTURA REPORTADA' uname -m
section 'KERNEL' uname -r
section 'MODELO' sysctl -n hw.model
section 'PROCESADOR' optional_key machdep.cpu.brand_string
section 'NÚCLEOS FÍSICOS' sysctl -n hw.physicalcpu
section 'NÚCLEOS LÓGICOS' sysctl -n hw.logicalcpu
section 'MEMORIA RAM' memory_gib
section 'ALMACENAMIENTO RAÍZ' df -h /
section 'VIRTUALIZACIÓN' optional_key kern.hv_support
printf '\n=== FIN DEL DIAGNÓSTICO (estado=%s) ===\n' "$status"
exit "$status"
```

El script emplea `pipefail` para detectar errores de la consulta de RAM; captura fallos de consultas individuales para continuar el inventario y devuelve un estado no satisfactorio cuando existen datos incompletos. No crea archivos por sí mismo, no necesita privilegios y no modifica el host. Las consultas opcionales ausentes se clasifican conservadoramente como inventario incompleto; no implican una avería.

### Ejecución y conservación de evidencia

Guarda el código en `scripts/inventory-macos.sh`. Desde `inventory/`:

```bash
bash -n scripts/inventory-macos.sh
bash scripts/inventory-macos.sh
echo "$?"
```

| Código | Significado |
|---|---|
| 0 | Consultas completadas; no equivale a compatibilidad garantizada. |
| 1 | Una o más consultas incompletas o fallidas. |
| 64 | Argumentos no admitidos. |
| 69 | Plataforma o dependencia no disponible. |

Para guardar evidencia local sin sobrescribir accidentalmente:

```bash
mkdir -p reports
(
    umask 077
    set -o noclobber
    bash scripts/inventory-macos.sh > reports/host-01.txt 2>&1
)
```

La redirección crea un archivo local y `mkdir` crea el directorio si no existe; son las únicas modificaciones previstas en este procedimiento opcional. Si el archivo existe, el shell impide sobrescribirlo. Revisa el código de salida y el contenido antes de compartirlo. El modelo, versión y datos del almacenamiento todavía pueden identificar indirectamente al entorno.

### Criterios de aceptación

El script supera la comprobación sintáctica, muestra todas las secciones y señala consultas fallidas. La ejecución real en macOS y sus pruebas negativas quedan pendientes.

---

## Interpretación para un laboratorio WildFly

| Dato | Decisión que informa | Comprobación posterior |
|---|---|---|
| macOS y kernel | Compatibilidad del hipervisor y herramientas | Matriz oficial de versiones |
| Arquitectura | JDK, imágenes de VM y bibliotecas nativas | Arquitectura de binarios e invitados |
| Núcleos | Distribución de vCPU y concurrencia | Prueba de carga |
| RAM | Presupuesto de memoria para host, invitados y JVM | Medir presión durante ejecución |
| Almacenamiento | Ubicación y crecimiento de imágenes y registros | Medir espacio real del destino |
| Hipervisor | Viabilidad preliminar de virtualización | Arrancar una VM compatible |

WildFly utiliza Java, pero las distribuciones del JDK, las bibliotecas nativas, las imágenes de contenedores y los sistemas invitados pueden depender de la arquitectura. El presupuesto de memoria debe incluir el host, cada invitado, sus procesos, heap y memoria no heap de la JVM, además de un margen para picos. No asignar todos los recursos físicos al laboratorio sin evaluar la carga.

---

## Diagnóstico y resolución de problemas

| Síntoma | Causa posible | Diagnóstico | Acción y verificación |
|---|---|---|---|
| `command not found` | PATH incompleto o shell incorrecto | `command -v sysctl` | Revisar PATH y repetir. |
| Clave sysctl desconocida | Diferencia de plataforma o versión | `sysctl hw` | Consultar documentación local y usar alternativa. |
| `x86_64` en Mac Apple Silicon | Rosetta | `sysctl -n sysctl.proc_translated` | Abrir sesión nativa y contrastar. |
| RAM vacía | Error en la consulta o tubería | `sysctl -n hw.memsize` | Revisar salida y ejecutar script con pipefail. |
| Espacio inesperado | Volúmenes APFS compartidos | `df -h "$HOME"` | Confirmar destino y contenedor APFS. |
| Hipervisor reporta 0 | Restricción del entorno | Revisar plataforma y documentación | Validar soporte antes de desplegar VMs. |
| Hipervisor reporta 1 pero VM falla | Incompatibilidad, configuración u otra causa | Revisar registros del hipervisor | Corregir según evidencia y repetir arranque. |

Ninguno de estos síntomas demuestra por sí solo una causa raíz. Conservar los mensajes de error y contrastarlos con la configuración real.

---

## Pruebas y validación

| ID | Prueba | Procedimiento | Resultado esperado | Estado |
|---|---|---|---|---|
| T01 | Plataforma | `uname -s` | Darwin | Pendiente en macOS |
| T02 | Sistema | `sw_vers` | Versión identificada | Pendiente |
| T03 | Arquitectura | Comparar uname, chip y Rosetta | Arquitectura nativa identificada | Pendiente |
| T04 | CPU | Consultar ambas claves de núcleos | Valores enteros positivos | Pendiente |
| T05 | RAM | Comparar bytes y GiB | Conversión correcta | Pendiente |
| T06 | Disco | Consultar raíz y destino | Espacio identificado | Pendiente |
| T07 | Hipervisor | Consultar kern.hv_support | Valor o error documentado | Pendiente |
| T08 | Sintaxis | `bash -n scripts/inventory-macos.sh` | Código 0 | Consultar informe de generación |
| T09 | Plataforma incorrecta | Ejecutar script en Linux | Código 69 | Consultar informe de generación |
| T10 | Argumentos incorrectos | Ejecutar con argumento | Código 64 | Consultar informe de generación |
| T11 | Clave ausente | Simular fallo en entorno de prueba | Mensaje y código 1 | Pendiente |
| T12 | VM de prueba | Arrancar invitado compatible | Inicio satisfactorio | Fuera del alcance inicial |

No se dispone de evidencias de ejecución en un equipo macOS. Las pruebas de sintaxis o controles de flujo en Linux no sustituyen una validación del inventario en macOS.

---

## Seguridad, operación y mantenimiento

Las consultas no requieren respaldo previo del sistema ni procedimientos de reversión porque no alteran la configuración. Si se guarda el script o su reporte, se crean archivos locales; pueden conservarse o eliminarse según la política de retención. No es necesario desactivar SIP, Gatekeeper ni otros controles de seguridad.

Evita publicar hostname real, números de serie, UUID, nombres de volúmenes, rutas personales y cualquier dato de infraestructura confidencial. La etiqueta `host-01` es ilustrativa. Los datos técnicos aparentemente inocuos también pueden ser sensibles al combinarse.

Repite el inventario después de una actualización importante de macOS, un cambio de equipo, una modificación del almacenamiento o antes de ampliar el laboratorio. Compara los reportes en un almacenamiento de acceso restringido. Consulta las páginas de manual de la versión instalada cuando cambie el comportamiento de las herramientas.

---

## Referencia rápida de comandos

| Actividad | Comando | Propósito |
|---|---|---|
| Versión de macOS | `sw_vers` | Identificar producto y compilación |
| Nombre | `hostname` | Identificar host actual |
| Arquitectura reportada | `uname -m` | Identificar arquitectura del entorno |
| Kernel | `uname -r` | Consultar versión Darwin |
| Modelo | `sysctl -n hw.model` | Identificar modelo |
| Procesador | `sysctl -n machdep.cpu.brand_string` | Consultar descripción |
| Núcleos físicos | `sysctl -n hw.physicalcpu` | Consultar núcleos físicos |
| Núcleos lógicos | `sysctl -n hw.logicalcpu` | Consultar unidades lógicas |
| RAM en bytes | `sysctl -n hw.memsize` | Consultar memoria instalada |
| Disco raíz | `df -h /` | Consultar espacio |
| Hipervisor | `sysctl -n kern.hv_support` | Consultar disponibilidad |
| Manual local | `man sysctl` | Consultar opciones y comportamiento |

---

## Checklist operativo

- [ ] Confirmar sesión macOS.
- [ ] Registrar versión y compilación.
- [ ] Registrar kernel y hostname anonimizado.
- [ ] Confirmar arquitectura nativa y posible traducción Rosetta.
- [ ] Identificar modelo, procesador y núcleos.
- [ ] Registrar RAM con unidades correctas.
- [ ] Identificar espacio disponible en destino de VMs.
- [ ] Consultar disponibilidad del hipervisor.
- [ ] Revisar errores y datos faltantes.
- [ ] Anonimizar evidencias antes de compartirlas.
- [ ] Verificar compatibilidad del software e invitados elegidos.
- [ ] Realizar prueba de arranque antes de declarar listo el laboratorio.

---

## Conclusiones

El inventario inicial permite establecer una línea base reproducible antes de diseñar una infraestructura WildFly. Su utilidad depende de interpretar correctamente las unidades, distinguir arquitectura nativa de la reportada y entender los límites de las consultas de almacenamiento y virtualización. El procedimiento automatizado mejora la detección de errores sin modificar el sistema. La selección definitiva de recursos y la preparación del entorno siguen condicionadas a los datos reales del host y a pruebas posteriores.

---

## Referencias técnicas

- [Apple Developer — Hypervisor](https://developer.apple.com/documentation/Hypervisor): disponibilidad de las API del hipervisor.
- [Apple Developer — About the Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment): detección de ejecución traducida.
- [Apple Developer — Addressing architectural differences in your macOS code](https://developer.apple.com/documentation/apple-silicon/addressing-architectural-differences-in-your-macos-code): diferencias de arquitectura y consultas sysctl.
- [Apple Developer — sysctlbyname](https://developer.apple.com/documentation/kernel/1387446-sysctlbyname): consulta programática de atributos del sistema.
- Manuales locales de macOS: `man sw_vers`, `man hostname`, `man uname`, `man sysctl`, `man awk`, `man df`, `man diskutil`, `man system_profiler`. Su contenido depende de la versión instalada y debe consultarse en el host.
