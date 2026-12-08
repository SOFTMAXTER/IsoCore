# IsoCore v1.3.6 by SOFTMAXTER

<p align="center">
  <img width="350" height="150" alt="IsoCore Logo" src="https://github.com/user-attachments/assets/2672db7d-05d8-4666-a880-7ef9234fc242" />
</p>

## Descripción General

**IsoCore** es un motor desarrollado en PowerShell, provisto de una interfaz gráfica (GUI) robusta. Su propósito principal es la generación automatizada, controlada y segura de medios de instalación de Windows en formato ISO, garantizando una compatibilidad absoluta de arranque dual (Legacy BIOS y UEFI).

La herramienta está dirigida a ingenieros de sistemas, administradores de TI, técnicos de soporte y entusiastas del *modding* o *sysprep* de Windows (OEM customization). IsoCore resuelve la complejidad de empaquetar imágenes personalizadas (`.wim` o `.esd`), permitiendo inyectar respuestas desatendidas (OOBE) e integrar de forma transparente paquetes de personalización de marca o scripts de post-instalación. El proceso se ejecuta de forma fluida y optimizada.

## Características Principales

* **Arranque Dual Híbrido Estricto y Perfiles Adaptativos:** Generación de imágenes con sectores de arranque duales utilizando los binarios nativos del ADK: `etfsboot.com` (BIOS) y `efisys.bin`/`efisys\_noprompt.bin` (UEFI), con soporte para arquitecturas x86, x64 y ARM64 (perfil UEFI-only forzado en fuentes ARM64) e imágenes `install.wim`, `install.esd` o conjuntos divididos `install\*.swm`. Incluye reintento automático entre perfiles de `oscdimg.exe` (`OPTIMIZADO` con `BootOrder` para fuentes mayores a 4.5 GB, `ESTANDAR` y `COMPATIBILIDAD`).
* **Verificación de Integridad del Motor:** Antes de cada ejecución, IsoCore localiza `oscdimg.exe` en `Tools\\`, en las rutas estándar del Windows ADK (`amd64`, `arm64`, `x86`) o en el `PATH`, calcula su hash SHA-256 y valida su firma Authenticode verificando que corresponda a Microsoft (`CN=Microsoft` y `O=Microsoft Corporation`). Si no puede confirmarse una firma válida, se advierte al usuario y se solicita confirmación explícita antes de continuar.
* **Análisis DISM Inteligente:** Extracción de metadatos de la imagen origen (`install.wim`, `install.esd` o respaldo desde `sources\\boot.wim` en conjuntos SWM). El sistema autogenera etiquetas de volumen precisas basándose en la arquitectura, edición e idioma (priorizando `sources\\lang.ini`, seguido de `DefaultLanguage`/`Language` de DISM y primer idioma instalado como respaldo, ej. `CCCOMA\_X64FRE\_EN-US\_DV9`), y mantiene un caché de 30 minutos por huella rápida (descartando automáticamente resultados con errores).
* **Pestaña "Info WIM / ESD" (Diagnóstico Avanzado):** Módulo independiente (`IsoCore.ImageInfo.psm1`) para inspeccionar cualquier `.wim`/`.esd` por unidad, carpeta o archivo. Lista todos los índices (Nombre, Tamaño, Arquitectura, Versión, Build, Idiomas) con filtros, búsqueda y ordenamiento por columna. Incluye comparación entre dos imágenes, inventario de paquetes/controladores/características por índice, verificación DISM completa del archivo y exportación segura a CSV/HTML/JSON (con protección contra inyección de fórmulas en CSV, escape HTML y versión sincronizada con IsoCore). Si el módulo no está presente junto al script, la pestaña se degrada a un aviso con opción de reintento, sin afectar el resto de la aplicación.
* **Consultas DISM Aisladas y Resilientes:** Todas las operaciones de la pestaña "Info WIM / ESD" —incluida la lectura básica `Get-WindowsImage` (límite de 300 s por consulta), montajes de solo lectura, exportaciones y consultas de registro offline— se ejecutan en procesos hijos controlados con límite de tiempo y cancelación cooperativa segura, evitando bloquear la interfaz o el cierre de la aplicación. Cada operación genera su propio registro DISM y diagnóstico independiente en `Logs/` (`DISM\_InfoWIM\_\*.log` / `InfoWIM\_\*.txt`, incluyendo trazas de `reg.exe unload`), y toda liberación de montaje pendiente se confirma doblemente antes de eliminar completamente `Mount`, `Scratch` y las carpetas temporales `%TEMP%\\IsoCore\_Info\_\*`.
* **Procesamiento en Segundo Plano:** El cálculo de tamaño de directorios, la lectura en vivo de los logs del motor de compilación (`oscdimg.exe`) y la generación de hashes operan de manera transparente sin interrumpir el uso de la aplicación principal.
* **Inyección Automatizada OOBE:** Capacidad de seleccionar un archivo de respuesta desatendida (`autounattend.xml`), validarlo de forma estricta con DTD deshabilitado (`DtdProcessing::Prohibit`, sin `XmlResolver`) e inyectarlo en la raíz del medio de instalación antes de la compilación, respaldando y restaurando cualquier `autounattend.xml` previo si existía.
* **Integración Nativa con MRP:** Módulo dedicado para la búsqueda, validación y despliegue automático de paquetes *Multi OEM/Retail Project* (`\*MRP\*.zip`) directamente en `\\sources`. La extracción se realiza en *streaming* directamente desde el ZIP abierto, con protecciones contra *Zip Slip*, enlaces simbólicos o *reparse points* y límites anti-*Zip Bomb* (hasta 10,000 entradas y 1 GB descomprimido), integrando su tamaño en el cálculo de espacio libre, comprobación FAT32 y umbral `BootOrder`.
* **Sanitización Estricta UDF:** Motor de validación de texto en tiempo real para asegurar que la etiqueta de volumen cumpla con los estándares ISO 9660 / UDF (máximo 32 caracteres, conversión a mayúsculas, restricción a caracteres alfanuméricos y guiones).
* **Verificación de Integridad y Transacción de Salida:** Cálculo automático y exportación del Hash SHA-256 (`.sha256`) seguido de una verificación post-build que monta la ISO (`Mount-DiskImage`) para validar estructura de arranque, `sources\\boot.wim`, imagen de instalación, archivos inyectados y etiqueta de volumen UDF. Toda compilación opera con respaldo previo y *rollback* automático ante fallos, cancelación o cierre forzado (incluida la fase de cálculo SHA-256 y verificación).
* **Sistema de Limpieza (Cleanup):** Algoritmo que restaura archivos originales respaldados y garantiza la eliminación segura de archivos y subdirectorios intermedios vacíos creados durante las inyecciones tras finalizar, fallar o cancelar la tarea, manteniendo limpio el directorio origen.
* **Registro de Eventos (Logging):** Generación automática de logs detallados (`Registro.log` y logs de compilación por fecha en `Logs/`, usando rutas literales compatibles con caracteres especiales como corchetes `\[` `]`), junto con captura automática de logs ante errores o interrupciones para auditar cada fase del proceso.

## Requisitos

Para garantizar el correcto funcionamiento del motor de compilación, el entorno de ejecución debe cumplir estrictamente con lo siguiente:

* **Sistema Operativo y Motor:** Windows 10 o Windows 11 (Arquitectura de 64 bits recomendada) con **Windows PowerShell 5.1** (incluido de serie). Si ejecutas `Script\\IsoCore.ps1` directamente desde PowerShell sin usar `IsoCore.exe` bajo la política `RemoteSigned`, desbloquea antes los scripts con `Unblock-File -Path .\\Script\\\*.ps\*`.
* **Permisos:** Ejecución con privilegios elevados de Administrador. Necesario para leer imágenes WIM/ESD, montar imágenes ISO en la verificación post-build y ejecutar `oscdimg.exe` o `dism.exe`.
* **Sistema de Archivos en Destino:** Para imágenes de **4 GB o superiores**, la unidad de destino debe usar **NTFS, exFAT o ReFS** (IsoCore detecta y bloquea automáticamente destinos **FAT32** cuando el tamaño efectivo alcanza el límite de 4 GB).
* **Dependencia del Motor de Compilación:** La herramienta requiere el binario `oscdimg.exe`. IsoCore busca automáticamente en `Tools\\`, en las carpetas del ADK (`amd64`, `arm64`, `x86`) y en el `PATH`; si no se detecta, pedirá al usuario localizarlo manualmente mediante un cuadro de diálogo.

  * ⚠️ **Aclaración sobre oscdimg.exe:** El proyecto incluye una copia de `oscdimg.exe` en la carpeta `Tools/` con fines estrictamente prácticos para que puedas probar la herramienta inmediatamente tras descargarla. Sin embargo, se recomienda encarecidamente eliminar este archivo del directorio y utilizar el motor original descargando e instalando el [Windows Assessment and Deployment Kit (ADK) oficial de Microsoft](https://learn.microsoft.com/es-es/windows-hardware/get-started/adk-install).

## Modo de Uso y Estructura

### Estructura de Directorios

Para un despliegue adecuado y detección automática de componentes (como herramientas de terceros y paquetes MRP), respeta la siguiente jerarquía de archivos:

&#x20;   TuCarpetaPrincipal/
    │
    ├── IsoCore.exe            <-- Ejecutable Lanzador
    ├── LICENSE.txt            <-- Licencia MIT del proyecto
    ├── Logs/                  <-- Generada automáticamente para Registro.log, ISO\_Build\_\*.log y trazas DISM
    ├── Tools/                 <-- Directorio clave para dependencias:
    │   ├── oscdimg.exe        <-- (Ver aclaración en sección Requisitos)
    │   └── Archivo\_MRP.zip    <-- Archivo ZIP cuyo nombre contenga 'MRP' (ej. MRP.zip)
    └── Script/
        │
        ├── IsoCore.ps1                 <-- Código fuente principal de la aplicación
        └── IsoCore.ImageInfo.psm1      <-- Módulo opcional: pestaña "Info WIM / ESD" (Diagnóstico)


### Flujo de Ejecución y Menú Principal

1. **Configuración de Imagen:** Utiliza el explorador para definir la **Carpeta Origen** (debe contener la estructura extraída de una ISO de Windows: `boot\\`, `efi\\`, `sources\\`). Luego, define la ruta de salida del **Archivo ISO Destino**.
2. **Automatización OOBE (Opcional):** Define un archivo de configuración desatendida, o habilita la casilla de inyección MRP para desplegar herramientas OEM automáticas.
3. **Validación de Origen:** Observa el panel de telemetría. La herramienta verificará en tiempo real la existencia de los binarios de arranque, calculará el peso de los archivos a compilar y validará si existe espacio suficiente en el disco destino.
4. **Compilación:** Haz clic en "CREAR ISO BOOTEABLE". IsoCore bloqueará los controles contra reentrancia, ejecutará el *preflight* de la fuente, aplicará las inyecciones configuradas recalculando el espacio y límite FAT32 efectivos, lanzará `oscdimg.exe` mostrando el progreso en tiempo real y finalizará calculando el SHA-256 y verificando la ISO montada antes de confirmar la salida.

## Componentes de Terceros y Créditos Adicionales

### Proyecto MRP (Multi OEM/Retail Project)

IsoCore incluye soporte nativo y automatizado para inyectar este poderoso conjunto de herramientas. Es importante destacar que el paquete MRP es un proyecto externo e independiente. Todo el crédito por el desarrollo, el mantenimiento y la evolución continua de los scripts integrados en MRP corresponde enteramente a su creador y a la comunidad que lo respalda.

⚠️ **Aviso de Uso y Alcance Educativo:** El paquete MRP proporcionado mediante este enlace: https://acortar.link/dFE5TE está diseñado y configurado para utilizarse **únicamente para la inyección de logotipos e información de soporte OEM** de los fabricantes de hardware. Su inclusión tiene fines estrictamente **educativos** e ilustrativos sobre cómo funciona el despliegue desatendido en entornos corporativos. IsoCore no promueve ni asume responsabilidad por la modificación manual de dicho paquete para alterar mecanismos de licenciamiento.

* 📥 **Obtén las últimas actualizaciones de MRP y da soporte a su creador original visitando el foro oficial en:** [My Digital Life (MDL) Forums](https://forums.mydigitallife.net/threads/multi-oem-retail-project-mrp-mk3.71555/) *(Requiere registro en la comunidad).*

## Notas de Seguridad y Mejores Prácticas

* **Falsos Positivos (Antivirus y MRP):** Si habilitas la inyección del paquete MRP, utiliza únicamente un paquete obtenido de una fuente confiable y revisado previamente. Algunos paquetes pueden contener utilidades que Windows Defender o soluciones antivirus de terceros detecten, bloqueen o pongan en cuarentena durante la extracción en `\\sources` (provocando una ISO incompleta o corrupta). IsoCore no desactiva la protección del sistema ni omite alertas de seguridad.
* **Caracteres en la Carpeta Origen:** Evita los caracteres `#` y `,` en la ruta de la carpeta origen, ya que `oscdimg.exe` los interpreta como delimitadores en `-bootdata:` (IsoCore rechaza estas rutas antes de compilar).
* **Manejo de Espacio en Disco:** Una imagen moderna de Windows modificada puede superar los 6 GB. Asegúrate de tener espacio libre suficiente (IsoCore estima un margen aproximado de +8 % + 256 MB sobre el tamaño efectivo de la fuente tras las inyecciones) en una partición NTFS, exFAT o ReFS si la imagen alcanza los 4 GB.
* **Manipulación Manual durante Compilación:** No abras, modifiques, ni bloquees ningún archivo de la carpeta origen mientras la herramienta esté trabajando en la generación de la imagen.

## Apoya el Proyecto

El desarrollo de estas herramientas de automatización y sus interfaces nativas requiere cientos de horas de ingeniería y pruebas continuas. Si IsoCore ha optimizado tu flujo de trabajo, ahorrándote tiempo y dolores de cabeza en tus despliegues, considera apoyar el desarrollo continuo:

* [💳 Donar vía PayPal](https://www.paypal.com/donate/?hosted_button_id=U65G2GXDTUGML)

## Autor y Colaboradores

* **Autor Principal:** SOFTMAXTER
* **Contacto y Blog:** [Visita el blog oficial de SOFTMAXTER](https://softmaxter.blogspot.com/)
* **Análisis y refinamiento de código:** Realizado en colaboración con **Gemini** para garantizar la estabilidad, eficiencia y calidad del script.

## Cómo Contribuir

Si eres desarrollador, sysadmin o entusiasta, tus contribuciones son bienvenidas para hacer este motor aún más robusto:

1. Realiza un *Fork* de este repositorio.
2. Crea una rama descriptiva para tu función (`git checkout -b feature/NuevaMejora`).
3. Haz *Commit* de tus cambios asegurándote de documentar el código (`git commit -m 'Añade nueva validación de directorios'`).
4. Haz *Push* a tu rama (`git push origin feature/NuevaMejora`).
5. Abre un *Pull Request* explicando detalladamente la lógica de tu modificación.

## Reporte de Errores y Soporte

Si experimentas un cierre inesperado, un fallo de compilación o un comportamiento anómalo en la interfaz, el sistema de registro (*Logging*) interno de la herramienta es vital para ayudarnos a diagnosticar el problema.

Para agilizar la resolución, por favor sigue estos pasos al abrir un *Issue* en GitHub:

1. **Fallo de Compilación:** Si la creación de la ISO falla, utiliza el botón **"Exportar Log"** en la interfaz para guardar el archivo `.txt` y adjúntalo a tu reporte.
2. **Fallo de la Interfaz/Script:** Si el error ocurre antes de compilar (ej. no se detecta la carpeta, falla el análisis), dirígete a la carpeta `Logs/` dentro del directorio del proyecto y adjunta el archivo **`Registro.log`**.
3. **Detalles del Entorno:** Incluye siempre tu versión de Windows, la versión del ADK que tienes instalada y los pasos exactos que realizaste antes de que ocurriera el fallo.
4. **Fallo en la Pestaña "Info WIM / ESD":** Cada consulta (lectura, comparación, inventario o verificación) genera su propio par de archivos en `Logs/`: un registro DISM (`DISM\_InfoWIM\_\*.log`) y un diagnóstico de la operación (`InfoWIM\_\*.txt`). Adjunta ambos archivos correspondientes al momento del fallo.

## Licencia

Este proyecto se distribuye bajo la **Licencia MIT**. Consulta el archivo [`LICENSE.txt`](./LICENSE.txt) incluido en la raíz del repositorio para el texto completo.

## Descargo de Responsabilidad

Este script y su código fuente se proporcionan "tal cual" (as is), sin garantías de ningún tipo, explícitas o implícitas, incluyendo pero no limitándose a las garantías de comerciabilidad e idoneidad para un propósito particular. El autor (SOFTMAXTER) no asume ninguna responsabilidad por pérdida de datos, imágenes ISO corruptas, interrupción de la actividad comercial o cualquier fallo en el despliegue del sistema operativo resultante del uso o incapacidad de uso de esta herramienta. Se recomienda encarecidamente probar exhaustivamente cualquier imagen generada en un entorno de máquina virtual (Hyper-V, VirtualBox, VMware) antes de su implementación en equipos físicos o entornos de producción.

