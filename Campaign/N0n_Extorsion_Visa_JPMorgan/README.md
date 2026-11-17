# N0n: listado de Visa y JPMorgan, con el vector en los proveedores

**Actor:** N0n (extorsión de datos, activo desde el 18-09-2026) · **Vector documentado:** credenciales de la cuenta AWS de Qubole usadas contra los roles de sus clientes · **TLP:CLEAR**
**Fecha del análisis:** 17-11-2026 · **Origen:** artículo de Cybernews del 17-11-2026 · **Contrastado:** Wiz, Sentra, SOCRadar, Bitdefender, ransomware.live, espejos del sitio de filtración y el master propio del Panorama LATAM · **Versión:** v1

El **16-11-2026, hacia las 12:08 UTC**, N0n agregó a **Visa** y a **JPMorgan Chase** a su sitio de filtración en Tor, en una ola de 22 organizaciones (con Mastercard, Walmart, Procter & Gamble, Nielsen y Validity) y con **48 horas** para negociar. Ese día nombró 59 organizaciones en 11 países.

**Lo que confirman las empresas.** Visa: el incidente nació en **un proveedor externo en Asia Pacífico**; sus sistemas no estuvieron involucrados y **no hay indicios de datos de tarjeta afectados**. No nombra al proveedor. JPMorgan: su caída de servicio fue **un error de software** y no tiene evidencia de ciberataque. **Lo que dice el actor, sin verificar:** perfiles de tarjetahabientes de Asia Pacífico (nombre, correo, móvil), reservas de viajes y restaurantes de clientes premium, historiales de campañas y, según alertas de Hackmanac, **qué banco emitió cada tarjeta**. Son datos de marketing y beneficios, no de pago.

**El vector es el proveedor.** N0n entra por un tercero y lista a los clientes de ese tercero. El caso con IOC es **Qubole**: entre el 14 y el 26-10-2026 un actor usó credenciales de la cuenta AWS de Qubole para asumir roles que decenas de clientes habían creado para esa plataforma, muchos ya en desuso (Wiz, Sentra, Mandiant). Wiz actualizó el 11-11: **N0n se adjudicó esa intrusión**. Expedia confirmó un ataque vía un «proveedor externo de plataforma de datos». **El vínculo entre Qubole y el proveedor de Visa o JPMorgan no está demostrado.** Otras pistas sin verificar: LiveRamp (listado el 11-11) y proveedores de datos de marketing en la misma ola (Validity, Zeta Global, Nielsen).

**Hallazgos propios (pasivos).** `ntpsync[.]io`, el dominio de camuflaje del beacon, **sigue resolviendo** hoy a `185[.]157[.]161[.]93`, una salida de la **VPN comercial OVPN**: el dominio se bloquea, la IP solo se vigila. Las **55 wallets** de rescate no registran **ningún movimiento** al 17-11-2026. En nuestro master hay **11 víctimas de N0n en LATAM** (Brasil 7, Ecuador 2, Argentina 1, Venezuela 1) y **ninguna en Chile**.

**Matiz necesario:** Bitdefender halló evidencia de algo más de 20 víctimas reales frente a más de 100 listadas. Un listado de N0n no prueba una intrusión.

## Evidencia

| | |
|---|---|
| ![Cadena del ataque](01_flujo_ataque.png) | ![Modelo del Diamante](02_modelo_diamante.png) |

| | |
|---|---|
| ![Cybernews, 17-11-2026](03_fuente_cybernews_visa_jpmorgan_17112026.png) | ![Espejo del listado de Visa](04_fuente_hookphish_listado_visa_17112026.png) |

| | |
|---|---|
| ![IOC de Wiz (Qubole)](05_fuente_wiz_iocs_qubole_17112026.png) | ![IOC de SOCRadar (N0n)](06_fuente_socradar_iocs_n0n_17112026.png) |

![ransomware.live ya no publica el detalle de las víctimas de N0n](07_fuente_ransomwarelive_n0n_17112026.png)

Capturas de las fuentes citadas, con crédito a cada una: Cybernews, HookPhish, Wiz Research, SOCRadar y ransomware.live.

## Documentos

- **[`N0n_Extorsion_Visa_JPMorgan_17112026.txt`](N0n_Extorsion_Visa_JPMorgan_17112026.txt)**: ficha completa con resumen, línea de tiempo, lo observado, indicadores, qué **no** es un IOC, pistas hacia los proveedores, evaluación de las fuentes (Admiralty), MITRE ATT&CK, acciones y lo que no se pudo verificar.
- **[`iocs.txt`](iocs.txt)**: solo indicadores, con acción por línea (`[BLOQUEAR]` / `[DETECTAR]` / `[VIGILAR]` / `[NO ES UN IOC]`), defanged. Incluye las consultas de CloudTrail para quien tuvo integración con Qubole.
- **[`evidencia_fuentes_17112026.txt`](evidencia_fuentes_17112026.txt)**, **[`evidencia_recon_17112026.txt`](evidencia_recon_17112026.txt)**, **[`evidencia_wallets_17112026.txt`](evidencia_wallets_17112026.txt)** y la respuesta cruda de la API de ransomware.live: evidencia con hora UTC. Sumas en **[`evidencia.sha256`](evidencia.sha256)**.

## Lo que no se pudo verificar ni se publica

- **Si ya se publicaron datos de Visa o JPMorgan:** no se visitó el sitio en Tor.
- **Cuándo vence el plazo de 48 horas:** Cybernews no da la hora de inicio. Si corre desde el listado, vence hacia el 18-11-2026 a las 12:08 UTC.
- **El nombre del proveedor de Visa en Asia Pacífico.** Por el tipo de datos calza con una plataforma de beneficios premium, conserjería o campañas: es una inferencia.
- **Si Mastercard confirmó o negó algo.**
- **Víctimas chilenas:** ninguna fuente las menciona.

---
*Intellroom Threat Intelligence: análisis pasivo. No se contactó la infraestructura del actor ni se descargó nada. Las ideas de detección son hipótesis: validar antes de desplegar.*
