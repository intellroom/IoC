# This project is for share IoC's to the community from my own investigations.

## Índice

Todas las campañas del repositorio, con enlace directo a su carpeta. Cada carpeta tiene un `README.md` con el resumen y, en las campañas recientes, un `iocs.txt` listo para bloqueo rápido.

### Cómo compartir un enlace

Desde el 23-09-2026 las campañas están en `Campaign/` (antes `Campañas/`). La ruta ya no lleva ñ, así que **el enlace directo a una carpeta o a un `iocs.txt` se puede compartir tal cual**. Los enlaces antiguos a `Campañas/` dejaron de funcionar: busca la campaña en este índice.

Cada campaña tiene además un ancla corta, igual al nombre de su carpeta en minúsculas:

```
https://github.com/intellroom/IoC#macfinger_clickfix_macos
```

## Campañas (`Campaign/`)

Ordenadas de la más reciente a la más antigua.

### OpenDir_d0wnloadpdf_lat

**2026-12-21** · **OpenDIR confirmado** en `d0wnloadpdf[.]lat/files` (v2): no es un dominio suelto sino el **servidor de señuelos**, con 333 carpetas (259 nombres de dominio y 73 sondas), entre ellas `judm-pdf.lat` y `pdf-unico.lat`. Por nombre hay 34 de Chile (SII, Poder Judicial, PDI), 129 de Brasil y 3 de Ecuador, y **dos subdominios con la marca Santander**. Dos dominios del listado resuelven directo a `72[.]167[.]150[.]114`, la IP de `remoto[.]painelst[.]com` (C2 de Mispadu ya publicado), y urlscan vio otros dos en ella: es probable que sea el origen oculto. El dominio nació el 21-12 (NameSilo, Cloudflare; ZIP y VBS Valyria / Druvzi `Documentos.pdf-XXXXXX`). **Mispadu no está verificado** (no se ha visto la carga). Sin víctimas conocidas

[Carpeta](Campaign/OpenDir_d0wnloadpdf_lat) · [iocs.txt](Campaign/OpenDir_d0wnloadpdf_lat/iocs.txt)

### N0n_Extorsion_Visa_JPMorgan

**2026-11-17** · El grupo de extorsión **N0n** listó a **Visa** y **JPMorgan Chase** el 16-11-2026 (ola de 22 organizaciones, 48 horas para negociar). Visa confirma un incidente en **un proveedor externo en Asia Pacífico**, sin datos de tarjeta afectados; JPMorgan atribuye su caída a un error de software. El vector documentado de N0n son los **proveedores**: credenciales de la cuenta AWS de **Qubole** usadas contra roles de sus clientes (Wiz, Sentra, Mandiant; N0n se adjudicó la intrusión). Indicadores: 5 VPS del actor, `ntpsync[.]io` (activo), el sitio en Tor, consultas de CloudTrail, hashes del locker y de `sso_agent.iso` y 55 wallets sin movimientos. El vínculo entre Qubole y el proveedor de Visa no está demostrado. Sin víctimas chilenas conocidas

[Carpeta](Campaign/N0n_Extorsion_Visa_JPMorgan) · [iocs.txt](Campaign/N0n_Extorsion_Visa_JPMorgan/iocs.txt)

### OpenDir_BlockRazor_Loader

**2026-11-02** · Directorio abierto (`45[.]148[.]10[.]183:7788`, TECHOFF SRV LIMITED, AS48090, Ámsterdam) que un investigador (@Yusufcancakiir) halló con Hunt.io: 22 artefactos que se presentan como un kit de benchmark de latencia de transacciones con la marca **BlockRazor** y que, según su análisis estático, son un cargador multietapa (PDF con JavaScript y `/Launch`, PowerShell oculto con carga AES-CBC, tarea programada `xJR`, PowerShell copiado como `jpbE.exe`, shellcode inyectado y descargas en el puerto 9092). Indicadores: la IP y el SHA-256 de `Full.exe`; el investigador no confirma infección ni C2 final. **v2, hallazgo propio:** el puerto 80 de la misma IP sirve un panel «c3z1r // VANITY» para generar direcciones de billetera parecidas (envenenamiento de direcciones). El post no menciona Chile

[Carpeta](Campaign/OpenDir_BlockRazor_Loader) · [iocs.txt](Campaign/OpenDir_BlockRazor_Loader/iocs.txt)

### MopsStealer_C2_Podaon

**2026-10-27** · C2 activos de **MopsStealer**, infostealer nuevo para Windows (MalwareBazaar desde el 26-09-2026, ThreatFox desde el 18-10-2026, Malpedia sin descripción): el dominio `mops[.]to` y `45[.]91[.]202[.]47` y `45[.]91[.]202[.]146` en los puertos 408 y 1488, en Podaon SIA (empresa de Letonia, AS211381; IP en Países Bajos), más cinco SHA-256. Hallazgo propio: `mops[.]to` ya apunta a `89[.]105[.]213[.]118`, en el mismo sistema autónomo. Entrega por repositorios falsos según las etiquetas de abuse.ch. Sin víctimas chilenas conocidas

[Carpeta](Campaign/MopsStealer_C2_Podaon) · [iocs.txt](Campaign/MopsStealer_C2_Podaon/iocs.txt)

### OpenDir_Staging_Banca_SOAP

**2026-10-24** · Directorio abierto (`80[.]78[.]23[.]240:8080`, VPS de Njalla en Suecia) que un investigador (@Yusufcancakiir) halló con Hunt.io: 57 artefactos de preparación de ataque a una plataforma bancaria y de pagos (24 scripts Python contra Oracle, SSRS, WinRM y ASP.NET, Chisel con listener en el 8443 y dos PHP en Base64 que reenvían SOAP `ConsultaSdo` y `AplicaPago`). Único indicador de red: la IP, sin corroboración independiente; el investigador no demuestra un compromiso. El post no menciona Chile

[Carpeta](Campaign/OpenDir_Staging_Banca_SOAP) · [iocs.txt](Campaign/OpenDir_Staging_Banca_SOAP/iocs.txt)

### CARLIY0S_CyberCartel_AI_Swarm

**2026-10-22** · Según Straiker (21-10-2026): sistema multiagente de IA (**CARLIY0S**, marco PentAGI y modelos Claude, Kimi y Grok) atribuido a **CyberCartel** (Tr4nsHack Team) contra más de 400 bancos y fintech de LATAM, con foco en México; RCE por scripts Groovy en el panel de **Magnolia CMS** a través de proxies residenciales. Único IOC publicado: el servidor central `157[.]180[.]98[.]220` (Hetzner, Helsinki; puerto 8001 corroborado de forma pasiva) más nombres de archivo de caza. Sin hashes ni dominios: todo lo demás es afirmación de Straiker. El artículo no menciona Chile

[Carpeta](Campaign/CARLIY0S_CyberCartel_AI_Swarm) · [iocs.txt](Campaign/CARLIY0S_CyberCartel_AI_Swarm/iocs.txt)

### Grandoreiro_VBS_Dropper

**2026-10-15** · Adjunto `.vbs` de 4,7 MB (troyano bancario **Grandoreiro**, familia Delphi) que resultó ser un **dropper autónomo**: lleva el PE final embebido en base64, lo decodifica (MSXML `bin.base64` + ADODB.Stream), lo descomprime en `%PUBLIC%` (Shell.Application `CopyHere`) y lo ejecuta. Ofuscación por token `$<*[#\!=-^` eliminado con `Replace`. Payload `zSEcVPfulS.xnn` = **PE Delphi `MZP` inflado a 77,6 MB** (anti-AV). **Sin C2 en el VBS** (lo resuelve el PE en runtime). Análisis 100% estático. IOC sólido: SHA-256 del VBS `7e33693b…25ff37f8`.

[Carpeta](Campaign/Grandoreiro_VBS_Dropper) · [iocs.txt](Campaign/Grandoreiro_VBS_Dropper/iocs.txt)

### Casbaneiro_Painel_Gangster_Panel

**2026-10-15** · Troyano bancario Casbaneiro (Metamorfo/Ponteiro) con extensión Chromium maliciosa y panel de operador «Painel Gangster»; 8 servidores de panel/C2 (4 en BL Networks, 2 DigitalOcean, 1 Vultr, C2 Delphi `190[.]2[.]184[.]201` en Brasil), resolutor `n1[.]youconnectedssl[.]digital/pt.txt` y entrega por `euromasterx[.]com`; detectado en vivo el 15-oct por scanmalware.com. Objetivo: bancos PT/BR (la familia también ataca Chile, FortiGuard). Fuente: Unit 42. Solo análisis pasivo.

[Carpeta](Campaign/Casbaneiro_Painel_Gangster_Panel) · [iocs.txt](Campaign/Casbaneiro_Painel_Gangster_Panel/iocs.txt)

### VShell_OpenDir_Migracion_Panel

**2026-10-08** · Directorio abierto (`154[.]36[.]183[.]100:8899`) con un agente Linux en Go (VShell probable, no confirmado), C2 por TCP `:18089` con config AES-128-CBC embebida y scripts para migrar agentes desde el panel anterior `128[.]241[.]231[.]135`; persistencia `crond-helper.service`

[Carpeta](Campaign/VShell_OpenDir_Migracion_Panel) · [iocs.txt](Campaign/VShell_OpenDir_Migracion_Panel/iocs.txt)

### OpenDir_AD_Toolkit

**2026-09-29** · Directorio abierto (`131[.]123[.]43[.]239:8123`, VPS AlexHost) con un kit de intrusión a Active Directory: 115 archivos de enum LDAP, spraying, Kerberos, evasión de EDR, persistencia y loot

[Carpeta](Campaign/OpenDir_AD_Toolkit) · [iocs.txt](Campaign/OpenDir_AD_Toolkit/iocs.txt)

### SilverFox_WhatsApp_Malasia

**2026-09-28** · Silver Fox: ZIP por WhatsApp y carga lateral de DLL contra Malasia

[Carpeta](Campaign/SilverFox_WhatsApp_Malasia) · [iocs.txt](Campaign/SilverFox_WhatsApp_Malasia/iocs.txt)

### Phexia_macOS_Polygon_C2

**2026-09-28** (act. **2026-10-08**) · Phexia: stealer de macOS que lee su C2 desde un contrato en Polygon; C2 vigente `sayosay[.]cc`, 29 dominios en total; entrega ClickFix en Cloudflare Pages

[Carpeta](Campaign/Phexia_macOS_Polygon_C2) · [iocs.txt](Campaign/Phexia_macOS_Polygon_C2/iocs.txt)

### Macfinger_ClickFix_macOS

**2026-09-23** · Macfinger: ClickFix con reCAPTCHA falso contra macOS

[Carpeta](Campaign/Macfinger_ClickFix_macOS) · [iocs.txt](Campaign/Macfinger_ClickFix_macOS/iocs.txt)

### Erebus_C2_OpenDir

**2026-09-21** · Presunto C2 «Erebus» en un directorio abierto (AWS São Paulo)

[Carpeta](Campaign/Erebus_C2_OpenDir) · [iocs.txt](Campaign/Erebus_C2_OpenDir/iocs.txt)

### ShinyHunters_Okta_Report_Domains

**2026-09-17** · "Potencial campaña ShinyHunters" · dominios .report que copian tenants Okta reales

[Carpeta](Campaign/ShinyHunters_Okta_Report_Domains) · [iocs.txt](Campaign/ShinyHunters_Okta_Report_Domains/iocs.txt)

### PoderJudicial_Citacion_Mispadu

**2026-09-14** · Suplantación del Poder Judicial de Chile → distribución de Mispadu · en `Campaign/Phishing/`

[Carpeta](Campaign/Phishing/PoderJudicial_Citacion_Mispadu) · [iocs.txt](Campaign/Phishing/PoderJudicial_Citacion_Mispadu/iocs.txt)

### OpenDir_Operador_SurAsia

**2026-09-14** · Servidor de operador expuesto con toolkit ofensivo multi-producto

[Carpeta](Campaign/OpenDir_Operador_SurAsia) · [iocs.txt](Campaign/OpenDir_Operador_SurAsia/iocs.txt)

### Pfcloud_OpenDir_Staging

**2026-09-10** · Servidor de operador con kit contra FortiGate 60F

[Carpeta](Campaign/Pfcloud_OpenDir_Staging) · [iocs.txt](Campaign/Pfcloud_OpenDir_Staging/iocs.txt)

### MetLife_Archivador_Firebase

**2026-09-09** · "MetLife | Archivador": una cartera de seguros completa sobre Firebase gratuito · en `Campaign/Phishing/`

[Carpeta](Campaign/Phishing/MetLife_Archivador_Firebase) · [iocs.txt](Campaign/Phishing/MetLife_Archivador_Firebase/iocs.txt)

### BancoItau_Redirector_Comprometido

**2026-09-09** · Phishing Banco Itaú Chile → redirector alojado en el sitio de un tercero · en `Campaign/Phishing/`

[Carpeta](Campaign/Phishing/BancoItau_Redirector_Comprometido) · [iocs.txt](Campaign/Phishing/BancoItau_Redirector_Comprometido/iocs.txt)

### Smishing_Abono_Compensacion_CL

**2026-09-05** · Smishing "abono / compensación" → casino en línea sin licencia (Chile) · en `Campaign/Phishing/`

[Carpeta](Campaign/Phishing/Smishing_Abono_Compensacion_CL) · [iocs.txt](Campaign/Phishing/Smishing_Abono_Compensacion_CL/iocs.txt)

### SantaIsabel_50Aniversario

**2026-08-31** · Phishing "Santa Isabel — 50 aniversario" → robo de datos de tarjeta · en `Campaign/Phishing/`

[Carpeta](Campaign/Phishing/SantaIsabel_50Aniversario) · [iocs.txt](Campaign/Phishing/SantaIsabel_50Aniversario/iocs.txt)

### SharePoint_RCE_Chain

**2026-08-27** · SharePoint on-premise · cadena de RCE no autenticada

[Carpeta](Campaign/SharePoint_RCE_Chain) · [iocs.txt](Campaign/SharePoint_RCE_Chain/iocs.txt)

### Conversores_PDF_Falsos

**2026-08-27** · Conversores de PDF falsos → ClickFix → Infostealers

[Carpeta](Campaign/Conversores_PDF_Falsos) · [iocs.txt](Campaign/Conversores_PDF_Falsos/iocs.txt)

### WEL1DROPPER

**2026-08-11** · WEL1DROPPER / Flooding Dropper · en `Campaign/npm/`

[Carpeta](Campaign/npm/WEL1DROPPER%20)

### FortiBleed

**2026-07-07** · FortiBleed Unmasked · Lynx & INC Ransomware / operador TOXMAN

[Carpeta](Campaign/FortiBleed)

### Scattered Spider

**2025-07-31** · Scattered Spider · phishing EvilGinx contra Microsoft 365

[Carpeta](Campaign/Scattered%20Spider)

### ClickFix

**2025-07-10** · ClickFix · cluster de dominios (múltiples cortes) · en `Campaign/Amenazas_LATAM/`

[Carpeta](Campaign/Amenazas_LATAM/ClickFix)

### Netscaler

**2023-10-09** · Netscaler · infraestructura de C2

[Carpeta](Campaign/Netscaler)

### Zimbra_LATAM

**2023-08-19** · Zimbra LATAM · phishing contra webmail corporativo

[Carpeta](Campaign/Zimbra_LATAM)

### Phishing

Phishing (Campañas) · índice

[Carpeta](Campaign/Phishing)

### OpenClaw

OpenClaw · suplantación con dropper en shell (zsh)

[Carpeta](Campaign/OpenClaw)

### Amenazas_LATAM

Amenazas LATAM · indicadores agregados

[Carpeta](Campaign/Amenazas_LATAM)

## Otras categorías

Enlace directo a cada carpeta.

- **APT:** [APT38](APT/APT38), [Bad_Magic](APT/Bad_Magic), [BlindEagle](APT/BlindEagle), [Cyberwar](APT/Cyberwar), [Dark Pink](APT/Dark%20Pink), [Lazarus Group](APT/Lazarus%20Group), [Lazarus Group/Activation Q4 2022](APT/Lazarus%20Group/Activation%20Q4%202022), [Pharaohs_Team](APT/Pharaohs_Team)
- **Criptomineia:** [Criptomineia](Criptomineia), [GHOSTENGINE](Criptomineia/GHOSTENGINE)
- **Hacker_Groups:** [KillNet](Hacker_Groups/KillNet)
- **Hacktivism:** [Hacktivism](Hacktivism)
- **Malspam:** [Malspam_Agent_Tesla_sep2022](Malspam/Malspam_Agent_Tesla_sep2022), [McAfee-Aug2022](Malspam/McAfee-Aug2022), [Mispadu](Malspam/Mispadu), [Spear-Phishing](Malspam/Spear-Phishing)
- **Malware:** [BOTNET/Bokbot](Malware/BOTNET/Bokbot), [BOTNET/Gafgyt](Malware/BOTNET/Gafgyt), [Cryptojacking/PerlShellBot/27092023](Malware/Cryptojacking/PerlShellBot/27092023), [DanaBot](Malware/DanaBot), [Emotet](Malware/Emotet), [Stealer](Malware/Stealer), [Stealer/Formbook](Malware/Stealer/Formbook), [Stealer/Lumma](Malware/Stealer/Lumma), [Stealer/MacStealer](Malware/Stealer/MacStealer), [Stealer/NodeStealer](Malware/Stealer/NodeStealer), [Stealer/RedLine/02032023](Malware/Stealer/RedLine/02032023), [Troyano/AsyncRAT](Malware/Troyano/AsyncRAT), [Troyano/Bumblebee](Malware/Troyano/Bumblebee), [Troyano/Bumblebee/04042023](Malware/Troyano/Bumblebee/04042023), [Troyano/FakeBat](Malware/Troyano/FakeBat), [Troyano/Nitrogen](Malware/Troyano/Nitrogen), [Troyano/Romcom_RAT](Malware/Troyano/Romcom_RAT), [Troyanos_Bancarios/BBTOK](Malware/Troyanos_Bancarios/BBTOK), [Troyanos_Bancarios/Mekotio](Malware/Troyanos_Bancarios/Mekotio), [Troyanos_Bancarios/Qakbot](Malware/Troyanos_Bancarios/Qakbot), [Worm/Conficker](Malware/Worm/Conficker)
- **Phishing:** [CrediGestion_FacturaVencida](Phishing/CrediGestion_FacturaVencida), [CrediGestion_Kali365_PowerBI](Phishing/CrediGestion_Kali365_PowerBI), [legalnorte_cl_CrediGestion-CONASET](Phishing/legalnorte_cl_CrediGestion-CONASET), [Netflix](Phishing/Netflix)
- **Ransomware:** [Ransomware](Ransomware), [Akira](Ransomware/Akira), [BERT](Ransomware/BERT), [BianLian](Ransomware/BianLian), [BlackBasta](Ransomware/BlackBasta), [BlackCat](Ransomware/BlackCat), [CLOP](Ransomware/CLOP), [Cuba](Ransomware/Cuba), [ElDorado](Ransomware/ElDorado), [ESXIArgs](Ransomware/ESXIArgs), [LockBit](Ransomware/LockBit), [LockBit/Lockbit_on_word](Ransomware/LockBit/Lockbit_on_word), [RansomHouse/13092023](Ransomware/RansomHouse/13092023), [RansomHouse/14092023](Ransomware/RansomHouse/14092023), [RansomHouse/31012024](Ransomware/RansomHouse/31012024), [Rhysida](Ransomware/Rhysida), [Trigona](Ransomware/Trigona)
- **RAT:** [asyncRAT](RAT/asyncRAT), [janelaRAT](RAT/janelaRAT), [quasarRAT](RAT/quasarRAT), [Remcos](RAT/Remcos), [ruRAT](RAT/ruRAT), [Salat](RAT/Salat)
- **SMISHING:** [SMISHING](SMISHING)
- **Toolkits:** [Merlin](Toolkits/Merlin)

---
*Intellroom Threat Intelligence. Indicadores publicados con TLP:CLEAR.*

### ShareGoogle_SharePoint_MediaFire

Phishing por enlace de Google (share.google) a un SharePoint falso que entrega un ZIP en MediaFire; filtro por SO, anti-bot invisible y bloqueo por IP

[Carpeta](Campaign/ShareGoogle_SharePoint_MediaFire)
