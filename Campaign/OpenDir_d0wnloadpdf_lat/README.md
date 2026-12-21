# OpenDIR en d0wnloadpdf.lat: servidor de señuelos ZIP y VBS al estilo Mispadu, con 333 carpetas

**Dominio:** `d0wnloadpdf[.]lat` · **Registrado:** 21-12-2026 07:11 UTC en NameSilo, DNS de Cloudflare · **Ruta:** `/files` · **TLP:CLEAR**
**Fecha del hallazgo:** 21-12-2026 · **Contrastado:** 21-12-2026, 18:16 a 21:14 UTC · **v2** (la v1 no pudo ver el listado)

**Estado (21-12-2026, 21:14 UTC):** `d0wnloadpdf[.]lat` **cayó**: el registro lo puso en *client hold* (RDAP: último cambio a las 19:19 UTC) y hoy da NXDOMAIN en los resolutores públicos y en el servidor autoritativo de `.lat`. El servidor `72.167.150.114` sigue activo, y `gestordocumental[.]lat` y `documentacaofiscal[.]online` resuelven a él.

El 21-12-2026 llegó al analista de Intellroom la URL `d0wnloadpdf.lat/files` como un **OpenDIR** (directorio HTTP expuesto). Cloudflare la tapa con la advertencia «Suspected Phishing» y un desafío anti-bot, que las consultas automáticas de Intellroom no rodearon; **el analista abrió el listado en su navegador y pasó la advertencia a mano, por su cuenta.** Lo que muestra cambia el caso: no es un dominio suelto, es **el servidor que atiende a decenas de dominios de señuelo.**

**El listado** es de Apache 2.4.58 (Ubuntu) y tiene **333 carpetas y un video**. Cada carpeta lleva el nombre de un dominio (**259 nombres**) o de una sonda de prueba (73). Dentro están `judm-pdf.lat` y `pdf-unico.lat`, los dos kits anteriores, ya suspendidos. Por nombre, hay **34 de Chile** (SII, Poder Judicial, PDI, trabajo), **129 de Brasil** (notas fiscales, bancos, Mercado Livre) y 3 de Ecuador. **Dos subdominios llevan la marca Santander** (`santander.suportechatpj.online`, vivo hoy por Cloudflare, y `santander.ativarmodulo.online`, caído); su familia de nombres es portuguesa, así que apuntan a Brasil, sin verificar. De los 259 nombres, **106 resuelven hoy**, 119 dan NXDOMAIN y 31 SERVFAIL.

**La pista al panel de Mispadu:** `gestordocumental.lat` y `documentacaofiscal.online` resuelven **directo a `72.167.150.114`**, la IP de `remoto.painelst.com` (C2 ya publicado en [PoderJudicial_Citacion_Mispadu](../Phishing/PoderJudicial_Citacion_Mispadu)); urlscan vio `adobepdfronline.lat` y `oficinajudicialvirtual.online` servidos desde esa misma IP. VirusTotal vio en esa IP 37 dominios desde el 17-11 y **32 tienen carpeta en el listado**; además la liga a 8 archivos (3 VBS `update2-XXXXXX.vbs`, 2 DLL y 3 EXE, de 32 a 51 detecciones). Es **muy probable que sea el origen oculto de d0wnloadpdf.lat** (inferido, sin contacto directo). **Que sea Mispadu sigue sin comprobarse:** no se ha visto la carga.

**El servidor está activo:** las 9 carpetas tocadas entre las 15:15 y las 15:50 del 21-12 (hora del servidor) resuelven todas por Cloudflare. Cada carpeta sirve una página «Documento disponible» con un botón «Abrir documento» que pasa a «Documento listo»; el analista informa que no se descargó ningún archivo y que **el botón intentó abrir LibreOffice en su equipo**. El código de la página (leído sin pulsar el botón) muestra el mecanismo: el clic enseña una barra de progreso falsa, hace un `POST` a `/gerar/gerar.php` y navega a la `url` que responda el servidor. Ese `POST`, hecho después con la autorización del analista, devolvió un enlace **`search-ms:`**, el esquema de Windows Search, que abre el Explorador de Windows con una búsqueda de `*.zip` sobre un recurso **WebDAV** remoto (`\\d0wnloadpdf[.]lat@SSL\files\d0wnloadpdf[.]lat\<16 hex>`) y rotula la ventana «Downloads». Es una técnica conocida para que la víctima vea los ZIP como si fueran sus descargas (hipótesis: no se vio la ventana). Solo funciona en Windows; el analista usó un Mac. No se abrió el enlace ni se bajó el ZIP. Los nombres y comentarios del código están en portugués.

**Qué hacer:** bloquear `d0wnloadpdf[.]lat`, `gestordocumental[.]lat`, `documentacaofiscal[.]online`, `72[.]167[.]150[.]114` y los dos hashes; cazar en el historial de DNS y proxy los dominios que hoy no resuelven; vigilar, sin bloquear, `siiacess.lat`, `serviciosonlinefactura-sii.lat` y los subdominios `santander.` de `suportechatpj.online`. **Aparecer como carpeta no prueba que un dominio sea malicioso:** el servidor crea una carpeta por cada Host que recibe, y hay 73 sondas.

## Evidencia

| | |
|---|---|
| ![Cadena del ataque](01_flujo_ataque.png) | ![Modelo del Diamante](02_modelo_diamante.png) |

| | |
|---|---|
| ![Listado de /files en el navegador del analista](09_listado_files_navegador_21122026.jpg) | ![Página señuelo Documento disponible](10_senuelo_documento_disponible_21122026.jpg) |
| ![Página señuelo Documento listo](11_senuelo_documento_listo_21122026.jpg) | ![VirusTotal, dominio](03_vt_dominio_deteccion_21122026.jpg) |

| | |
|---|---|
| ![Comentario y voto en VirusTotal](04_vt_dominio_comunidad_21122026.jpg) | ![Relaciones del dominio](05_vt_dominio_relaciones_21122026.jpg) |
| ![VBS en VirusTotal](06_vt_vbs_Z0DU3X_21122026.jpg) | ![URL contactadas por el VBS](07_vt_vbs_urls_contactadas_21122026.jpg) |

![ZIP en VirusTotal](08_vt_zip_M1115P_21122026.jpg)

| | |
|---|---|
| ![Navegador del analista: d0wnloadpdf.lat no resuelve](14_dominio_nxdomain_navegador_analista_21122026.png) | ![Navegador del analista: el índice WebDAV tampoco](15_indice_webdav_nxdomain_navegador_analista_21122026.png) |

| | |
|---|---|
| ![VirusTotal, DNS pasivo de la IP 72.167.150.114](12_vt_ip_dns_pasivo_21122026.jpg) | ![VirusTotal, archivos y certificados de la IP](13_vt_ip_archivos_y_certificados_21122026.jpg) |

## Documentos

- **[`OpenDir_d0wnloadpdf_lat_21122026.txt`](OpenDir_d0wnloadpdf_lat_21122026.txt)**: ficha completa con resumen, línea de tiempo, lo observado, clasificación del listado, qué **no** es un IOC, MITRE ATT&CK marcado como observado o inferido, acciones y todo lo que no se pudo verificar.
- **[`iocs.txt`](iocs.txt)**: solo indicadores, con acción por línea (`[BLOQUEAR]` / `[DETECTAR]` / `[VIGILAR]` / `[NO ES UN IOC]`), defanged.
- **[`dns_pasivo_vt_72.167.150.114_21122026.tsv`](dns_pasivo_vt_72.167.150.114_21122026.tsv)** y **[`archivos_vt_72.167.150.114_21122026.tsv`](archivos_vt_72.167.150.114_21122026.tsv)**: las 44 resoluciones y los 8 archivos que VirusTotal liga a la IP, leídos el 21-12 entre las 19:35 y las 19:38 UTC (no se descargó ni analizó ningún archivo).
- **[`dns_caida_d0wnloadpdf_21122026.txt`](dns_caida_d0wnloadpdf_21122026.txt)** y **[`rdap_d0wnloadpdf_lat_estado_21122026_2114.txt`](rdap_d0wnloadpdf_lat_estado_21122026_2114.txt)**: la caída del dominio (DNS en cuatro resolutores y en el servidor autoritativo, y el RDAP con *client hold*), 21:12 a 21:14 UTC.
- **[`dominios_en_listado_21122026.csv`](dominios_en_listado_21122026.csv)**: los 334 nombres del listado con fecha del servidor, categoría **por nombre**, estado DNS del 21-12 y si comparten IP con el panel. No es una lista de bloqueo.
- **Evidencia cruda** con hora UTC: `listado_files_pegado_por_analista_21122026.txt` (texto pegado por el analista), `rdap_*`, `urlscan_*`, `certspotter_*`, `internetdb_*`, las cabeceras y la advertencia de Cloudflare (esta última **redactada**: se tapó la IP del analista y el token de la solicitud; ver `cloudflare_files_advertencia_NOTA.txt`) y `horas_y_alcance.txt`. El RDAP va recortado, sin contactos. Sumas en **[`evidencia.sha256`](evidencia.sha256)**.

## Correlación

Mismo patrón de kit que judm-pdf.lat y pdf-unico.lat (NameSilo, Cloudflare, `/d/<token>`, ZIP de 1,5 a 1,6 KB), y ahora **con carpeta propia en este servidor**. `remoto.painelst.com` está en [PoderJudicial_Citacion_Mispadu](../Phishing/PoderJudicial_Citacion_Mispadu) y comparte IP con cuatro dominios del listado. Es correspondencia de infraestructura, no de identidad del operador.

## Lo que no se pudo verificar ni se publica

- **Qué hay dentro de cada carpeta:** solo se vio la página señuelo de una carpeta de sonda.
- **Qué hay dentro de la carpeta WebDAV `/files/d0wnloadpdf.lat/<16 hex>` (nombre y contenido del ZIP), la segunda etapa del VBS y la familia final.** No se abrió el enlace ni se listó la carpeta, y ya no se puede: el dominio cayó antes de que el analista abriera el índice.
- **Que `72.167.150.114` sea el origen de d0wnloadpdf.lat:** las pruebas son indirectas (DNS, DNS pasivo de VirusTotal, urlscan, banner de Apache, carpeta homónima); Intellroom no se conectó a esa IP.
- **Si es Mispadu, y cuántos de los 259 nombres son señuelos reales:** la clasificación es por nombre y DNS, no por contenido.
- **La zona horaria del servidor, la fecha de creación de cada carpeta y si `santander.suportechatpj.online` imita a Santander Brasil, a Chile o a otro país.**
- **Cómo llega el enlace a la víctima y si hay víctimas en Chile.**
- Las 3 capturas y el listado son del analista; el hash es del archivo local.

---
*Intellroom Threat Intelligence: v2.5 del 21-12-2026. Ninguna muestra analizada; sin conexión directa a la IP del panel. El único contacto activo fue un `POST` a `/gerar/gerar.php`, hecho desde el navegador del analista con su autorización. Las ideas de detección son hipótesis: validar antes de desplegar.*
