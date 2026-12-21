# OpenDIR reportado en d0wnloadpdf.lat: dominio de entrega de ZIP y VBS al estilo Mispadu

**Dominio:** `d0wnloadpdf[.]lat` · **Registrado:** 21-12-2026 07:11 UTC en NameSilo, DNS de Cloudflare · **Ruta pedida:** `/files` · **TLP:CLEAR**
**Fecha del hallazgo:** 21-12-2026 · **Contrastado:** 21-12-2026, 18:16 a 18:25 UTC (fuentes pasivas y un GET a la URL) · **v1**

El 21-12-2026 llegó al analista de Intellroom la URL `d0wnloadpdf.lat/files` como un **OpenDIR** (directorio HTTP expuesto). **El listado no se pudo ver:** Cloudflare responde con la advertencia **«Suspected Phishing»** y un desafío anti-bot, que Intellroom no pasó ni rodeó. Por eso esta v1 **no confirma que sea un OpenDIR ni dice qué lista**; recoge lo que sí se verificó de forma pasiva.

El dominio tiene **11 horas** de vida al momento de la captura y ya lo marcan 5 de 92 motores de VirusTotal (Google Safe Browsing: phishing). VirusTotal liga dos archivos del mismo día con nombre en español y falsa extensión: **`Documentos.pdf-M1115P.zip`** (1,58 KB, 22/64) y **`Documentos.pdf-Z0DU3X.vbs`** (3,70 KB, 23/61, familia Valyria / Druvzi, un descargador ofuscado que evade depuración). El VBS pidió `/d/abfa2k2g?r=360761F15794` y recibió **403**, la misma forma de ruta y el mismo bloqueo a sandboxes que se vieron en pdf-unico.lat. **La segunda etapa nunca se ha visto.**

Hay un **parecido fuerte de kit** con judm-pdf.lat (panel de ZIP por clic de la campaña Mispadu «Tribunales de Justicia») y pdf-unico.lat: mismo registrador y DNS, ZIP de 1,5 a 1,6 KB y ruta `/d/<token>`. No es prueba de un mismo operador. Un usuario de VirusTotal comenta el dominio con las etiquetas Mispadu, RAT y Stealer y lo junta con `remoto.painelst.com`, ya listado como C2 en [PoderJudicial_Citacion_Mispadu](../Phishing/PoderJudicial_Citacion_Mispadu); **esa relación no está verificada.** No hay mención de Chile ni de un banco en este caso.

**Qué hacer:** bloquear el dominio y los dos hashes, y cazar en correo y proxy la ruta `/d/<token>?r=` y los nombres `Documentos.pdf-<6 caracteres>.zip` y `.vbs` aunque cambie el dominio. Vigilar `72[.]167[.]150[.]114`, la IP actual de `remoto.painelst.com`.

## Evidencia

| | |
|---|---|
| ![Cadena del ataque](01_flujo_ataque.png) | ![Modelo del Diamante](02_modelo_diamante.png) |

![VirusTotal, dominio](03_vt_dominio_deteccion_21122026.jpg)

| | |
|---|---|
| ![Comentario y voto en VirusTotal](04_vt_dominio_comunidad_21122026.jpg) | ![Relaciones del dominio](05_vt_dominio_relaciones_21122026.jpg) |
| ![VBS en VirusTotal](06_vt_vbs_Z0DU3X_21122026.jpg) | ![URL contactadas por el VBS](07_vt_vbs_urls_contactadas_21122026.jpg) |

![ZIP en VirusTotal](08_vt_zip_M1115P_21122026.jpg)

## Documentos

- **[`OpenDir_d0wnloadpdf_lat_21122026.txt`](OpenDir_d0wnloadpdf_lat_21122026.txt)**: ficha completa con resumen, línea de tiempo, lo observado, qué **no** es un IOC, MITRE ATT&CK marcado como observado o inferido, acciones y todo lo que no se pudo verificar.
- **[`iocs.txt`](iocs.txt)**: solo indicadores, con acción por línea (`[BLOQUEAR]` / `[DETECTAR]` / `[VIGILAR]` / `[NO ES UN IOC]`), defanged.
- **Evidencia cruda** con hora UTC: `rdap_*`, `certspotter_*`, `internetdb_*`, las cabeceras y la advertencia de Cloudflare (esta última **redactada**: se tapó la IP del analista y el token de la solicitud; ver `cloudflare_files_advertencia_NOTA.txt`) y `horas_y_alcance.txt`. El RDAP va recortado, sin contactos. Sumas en **[`evidencia.sha256`](evidencia.sha256)**.

## Correlación

Mismo patrón de kit que judm-pdf.lat y pdf-unico.lat (NameSilo, Cloudflare, `/d/<token>`, ZIP de 1,5 a 1,6 KB); `remoto.painelst.com` está en [PoderJudicial_Citacion_Mispadu](../Phishing/PoderJudicial_Citacion_Mispadu). Es correspondencia de modo de operación, no de identidad.

## Lo que no se pudo verificar ni se publica

- **El contenido de `/files` y si es un OpenDIR:** bloqueado por la advertencia de Cloudflare.
- **La segunda etapa** del VBS y la familia final.
- **Si el kit es Mispadu y si usa `remoto.painelst.com`:** solo hay un comentario de un usuario de VirusTotal.
- **Cómo llega el enlace a la víctima y si hay víctimas en Chile.**
- **Pendiente para la v2:** que un analista abra `/files` en un equipo aislado y con VPN, pase la advertencia por su cuenta y capture el listado.

---
*Intellroom Threat Intelligence: análisis pasivo del 21-12-2026. Sin muestras descargadas. Las ideas de detección son hipótesis: validar antes de desplegar.*
