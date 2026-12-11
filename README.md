# macOS Configuration Guides

**Guías técnicas de configuración, administración, seguridad y diagnóstico de sistemas macOS.**

Repositorio de documentación práctica para administradores de sistemas, desarrolladores e ingenieros de infraestructura que trabajan con macOS en entornos personales, empresariales, de desarrollo y laboratorio.

La documentación se organiza por categoría técnica, mediante procedimientos paso a paso, comandos de referencia y mecanismos de verificación, considerando equipos Intel y Apple Silicon cuando corresponda.

## Objetivos del repositorio

- Documentar procedimientos de configuración y administración de macOS.
- Facilitar el diagnóstico de problemas de almacenamiento, redes y servicios.
- Reunir comandos y buenas prácticas de seguridad.
- Documentar la preparación de entornos de desarrollo e infraestructura.
- Mantener documentación técnica reproducible, verificable y reutilizable.

---

## Índice

1. [Guías disponibles](#guías-disponibles)
2. [Estructura del repositorio](#estructura-del-repositorio)
3. [Organización de las guías](#organización-de-las-guías)
4. [Herramientas de referencia](#herramientas-de-referencia)
5. [Recomendaciones de uso](#recomendaciones-de-uso)
6. [Contribuciones](#contribuciones)
7. [Alcance](#alcance)

---

## Guías disponibles

### System Administration

| ID | Guía | Descripción |
|---|---|---|
| 01 | [Inventario de infraestructura macOS desde Terminal](guides/system/01-guia-tecnica-inventario-infraestructura-macos.md) | Identificación de las características del equipo y recopilación de información del sistema desde la línea de comandos. |

### Estado de la documentación

Las siguientes categorías representan las áreas de documentación disponibles y previstas.

| Categoría | Alcance | Estado |
|---|---|---|
| Storage | APFS, discos, volúmenes y almacenamiento. | Pendiente |
| Networking | Interfaces, DNS, rutas y conectividad. | Pendiente |
| Security | Permisos, FileVault, certificados, Keychain y SSH. | Pendiente |
| Services | Procesos, servicios y administración mediante launchd. | Pendiente |
| System Administration | Inventario, usuarios, configuración y mantenimiento del sistema. | 1 guía |
| Development | Homebrew, Git, Xcode Command Line Tools y entornos de desarrollo. | Pendiente |
| Virtualization | Máquinas virtuales, contenedores y laboratorios. | Pendiente |
| Troubleshooting | Registros, diagnóstico y resolución de problemas. | Pendiente |

---

## Estructura del repositorio

Estructura propuesta para organizar la primera guía y las futuras categorías:

```text
macos-config-guides/
├── README.md
├── guides/
│   ├── storage/
│   ├── network/
│   ├── security/
│   ├── services/
│   ├── system/
│   │   └── 01-macos-infrastructure-inventory.md
│   ├── development/
│   ├── virtualization/
│   └── troubleshooting/
└── assets/
    └── images/
```

- `guides/`: documentación técnica organizada por categoría.
- `assets/images/`: capturas de pantalla, diagramas y recursos gráficos.

Los directorios se incorporarán conforme se publiquen las guías correspondientes.

---

## Organización de las guías

### Estructura recomendada

1. **Objetivo:** propósito del procedimiento.
2. **Contexto técnico:** explicación del escenario o problema.
3. **Compatibilidad:** versión de macOS y arquitectura del equipo.
4. **Requisitos previos:** herramientas, permisos y dependencias.
5. **Procedimiento:** instrucciones paso a paso y explicación de comandos.
6. **Verificación:** comprobación de los cambios realizados.
7. **Prueba final:** validación funcional del resultado.
8. **Solución de problemas:** errores frecuentes y alternativas de diagnóstico.
9. **Reversión:** restauración de la configuración anterior, cuando sea posible.
10. **Referencias:** documentación oficial y recursos complementarios.

> Las secciones de verificación, prueba final y reversión se incluirán cuando sean aplicables.

### Convención de nombres

Los archivos utilizarán nombres descriptivos en minúsculas, separados por guiones y con numeración secuencial por categoría.

Ejemplos ilustrativos de nombres futuros (no son archivos existentes):

```text
01-diskutil-apfs-volume-management.md
01-network-dns-troubleshooting.md
01-homebrew-installation-configuration.md
```

---

## Herramientas de referencia

| Herramienta | Propósito |
|---|---|
| `sw_vers`, `uname` | Identificación del sistema y arquitectura. |
| `system_profiler` | Inventario de hardware y software. |
| `diskutil` | Administración de discos y volúmenes. |
| `networksetup`, `scutil`, `ifconfig` | Configuración y diagnóstico de redes. |
| `launchctl` | Administración de servicios mediante launchd. |
| `log`, `top`, `ps` | Diagnóstico de registros y procesos. |
| `security` | Administración de elementos del llavero y certificados. |
| `softwareupdate` | Consulta y administración de actualizaciones. |
| `xcode-select`, `git` | Herramientas de desarrollo. |
| `brew` | Gestión de paquetes mediante Homebrew (instalación independiente). |

---

## Recomendaciones de uso

Antes de ejecutar los procedimientos documentados:

- Verifica la versión de macOS con `sw_vers` y la arquitectura de ejecución con `uname -m`. Considera que Rosetta puede afectar el resultado de este último comando.
- Comprueba los permisos y dependencias requeridos.
- Considera las diferencias entre Intel y Apple Silicon, así como las rutas de instalación de herramientas.
- Revisa el impacto de los cambios sobre servicios y configuraciones existentes.
- Realiza respaldos antes de modificar discos o configuraciones críticas.
- Evita desactivar protecciones como System Integrity Protection (SIP), Gatekeeper o FileVault como solución rutinaria.
- Respeta las políticas de administración de dispositivos y privacidad del sistema.
- No publiques contraseñas, tokens, claves privadas ni información sensible.
- Prioriza las pruebas en entornos de laboratorio cuando sea posible.

**Importante:** La compatibilidad de los procedimientos puede variar según la versión de macOS, la arquitectura, los permisos y las políticas de seguridad del equipo.

---

## Contribuciones

Las mejoras, correcciones y nuevas guías son bienvenidas. Para mantener la consistencia documental:

- Respeta la organización por categoría y las convenciones de nombres.
- Indica las versiones y arquitecturas en las que se ha verificado el procedimiento.
- Explica el propósito y los efectos de cada comando.
- Incluye verificaciones y procedimientos de reversión cuando corresponda.
- Utiliza ejemplos reproducibles y evita información sensible.
- Prioriza la documentación oficial de las herramientas utilizadas.

---

## Alcance

Este repositorio estará orientado a la administración de macOS, almacenamiento, redes, seguridad, criptografía, servicios, automatización, virtualización y entornos de desarrollo.

Forma parte de una línea de documentación técnica complementaria a `linux-config-guides` y `windows-config-guides`, con criterios comunes de organización, verificación y mantenimiento.

---

**macOS Configuration Guides** — Documentación técnica práctica, verificable y reutilizable.
