# Directorio abierto con cargador multietapa y señuelo BlockRazor, y panel para envenenar direcciones

**IP:** `45[.]148[.]10[.]183` · **Servicios:** `hxxp://45[.]148[.]10[.]183/` (panel, puerto 80), `:7788` (directorio abierto) y `:9092` (descargas) · **Hosting:** TECHOFF SRV LIMITED (AS48090), Ámsterdam · **TLP:CLEAR**
**Fecha del hallazgo:** 02-11-2026 · **Origen:** post público de [@Yusufcancakiir](https://x.com/Yusufcancakiir/status/2117274184254357656) · **Contrastado:** 03-11-2026 (el post, sus cuatro imágenes, fuentes pasivas y una captura propia del puerto 80) · **v2**

El 2-11-2026 un investigador publicó que, buscando con Hunt.io, encontró un **directorio HTTP expuesto con 22 artefactos** que se presentan como un **kit para medir la latencia de transacciones en blockchain**, con PDFs de la marca **BlockRazor**. Según su análisis estático es un **cargador de malware en varias etapas**: `cover.ps1` genera estadísticas reales y en paralelo arranca `Setup.ps1` oculto; `exploit-launch.pdf` trae embebido `BlockRazor-Benchmark-Setup.exe` (idéntico a `Full.exe`) con JavaScript al abrir y una acción `/Launch`; y otro PDF enlaza a un `Setup.exe` en sus siete páginas.

Descifrada la carga AES-CBC de `Setup.ps1`, las etapas crean una **tarea programada oculta `xJR`** al iniciar sesión, copian PowerShell como **`jpbE.exe`**, guardan un lote en **`C:\ProgramData\RQOE\`** y cargan **shellcode inyectado en otro proceso**. Otros lanzadores apuntan a descargas en el puerto **9092**. El investigador **no confirmó infección ni el C2 final**, y aclara que el proyecto legítimo BlockRazor no tiene participación establecida: su marca es el señuelo. **El post no menciona Chile.**

**v2 (03-11-2026), hallazgo propio:** el analista de Intellroom abrió la raíz HTTP de la IP (puerto 80) a las 14:38 UTC, con una VPN con salida en EE.UU., y encontró un panel **«c3z1r // VANITY · MULTICHAIN ADDRESS GRINDER»**: un generador de direcciones de billetera (EVM y base58) que copian el inicio y el final de una dirección real. Es la herramienta del **envenenamiento de direcciones** (*address poisoning*): el atacante deja en el historial de la víctima una transferencia desde la dirección parecida, esperando que la copie en su próximo pago. Con el cargador y el generador en el mismo servidor, el objetivo probable es el **robo de cripto** (inferencia de Intellroom). La captura muestra el panel en reposo.

Lo que se dice del kit sale del post y sus imágenes: Intellroom no tiene muestras. La IP existe y su proveedor coincide con la captura, pero **Shodan InternetDB no ve los puertos 7788 ni 9092** (sí ve 22, 80, 443, 1080 y 8443 y la etiqueta como `scanner`; en el 80 está el panel). Sin atribución, actor ni familia.

**Qué hacer:** bloquear la IP con **fecha de revisión (2026-12-03)** y el SHA-256 de `Full.exe`, y cazar en los equipos los rastros que sobreviven a un cambio de infraestructura: tarea `xJR`, `jpbE.exe`, `C:\ProgramData\RQOE\` y `HKCU\Software\BlockRazor\Bench`.

## Correlación

Mismo investigador y misma vía (Hunt.io) que [OpenDir_Staging_Banca_SOAP](../OpenDir_Staging_Banca_SOAP), y misma **familia** de casos de infraestructura expuesta como directorio abierto: [OpenDir_AD_Toolkit](../OpenDir_AD_Toolkit), [Erebus_C2_OpenDir](../Erebus_C2_OpenDir) y [VShell_OpenDir_Migracion_Panel](../VShell_OpenDir_Migracion_Panel). La infraestructura no se repite: es correspondencia de modo de operación, no de identidad.

## Evidencia

| | |
|---|---|
| ![Cadena del ataque](01_flujo_ataque.png) | ![Modelo del Diamante](02_modelo_diamante.png) |

![El post](03_fuente_post_x_02112026.png)

![Listado del directorio en Hunt.io](04_fuente_listado_huntio_imagen1.png)

| | |
|---|---|
| ![cover.ps1](05_fuente_cover_ps1_imagen2.png) | ![Setup.ps1](06_fuente_setup_ps1_imagen3.png) |

![Ejecutable embebido en el PDF](07_fuente_pdf_embebido_imagen4.png)

![Panel c3z1r // VANITY en el puerto 80 (captura propia)](08_captura_panel_vanity_c3z1r_03112026.png)

## Documentos

- **[`OpenDir_BlockRazor_Loader_02112026.txt`](OpenDir_BlockRazor_Loader_02112026.txt)**: ficha completa con resumen, línea de tiempo, lo observado, qué **no** es un IOC, evaluación de la fuente (Admiralty), MITRE ATT&CK verificado, acciones y todo lo que no se pudo verificar.
- **[`iocs.txt`](iocs.txt)**: solo indicadores, con acción por línea (`[BLOQUEAR]` / `[DETECTAR]` / `[VIGILAR]` / `[NO ES UN IOC]`), defanged.
- **[`evidencia_recon_02112026.txt`](evidencia_recon_02112026.txt)** y las salidas crudas (`internetdb_*`, `rdap_ripe_*`, `ipinfo_*`, `ptr_*`, `urlscan_*`, `dominio_deluxstay-top.txt`): evidencia con hora UTC. El RDAP va recortado, sin contactos individuales. Sumas en **[`evidencia.sha256`](evidencia.sha256)**.

## Lo que no se pudo verificar ni se publica

- **El contenido de los archivos:** todo sale del post y sus imágenes; Intellroom no tiene muestras.
- **Si el directorio sigue expuesto** y si el 9092 responde: Intellroom solo capturó la raíz del puerto 80.
- **Si el panel se usa contra víctimas reales y quién es «c3z1r»:** la captura lo muestra en reposo y el alias no aparece en la web.
- **Los hashes de los otros 21 artefactos:** el post no los publica.
- **El C2 final, la familia del shellcode y cómo llega el kit a la víctima.**
- **Víctimas y atribución:** ninguna conocida.

---
*Intellroom Threat Intelligence: análisis pasivo más una captura propia de la raíz HTTP de la IP (03-11-2026 14:38 UTC). Sin muestras del kit. Las ideas de detección son hipótesis: validar antes de desplegar.*
