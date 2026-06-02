<div align="center">

# 🛡 AEGIS·SOC

### Plataforma de auditoría de ciberseguridad e inteligencia de superficie de ataque

**Grafos de ataque en tiempo real · inteligencia OSINT · hallazgos en vivo · dashboard estilo SOC.**

`Defensivo` · `Tiempo real` · `OSINT` · `MITRE ATT&CK`

</div>

---

> ⚠️ **Repositorio de presentación (showcase).** Muestra las **capacidades** del producto.
> **No** contiene código fuente, módulos de escaneo, lógica ni configuración. Ver [Código fuente](#-código-fuente).

---

## ⚠️ Uso ético

AegisSOC se diseñó **exclusivamente** para auditoría defensiva, *hardening* y formación. Realiza comprobaciones **observacionales** — sin *payloads* de explotación, sin malware, sin modificación de estado remoto.

> **Solo audita sistemas propios o con autorización explícita por escrito.** Un *allowlist* de objetivos actúa como puerta de autorización: la plataforma rechaza cualquier objetivo no autorizado.

---

## 🎯 El problema que resuelve

Los equipos de seguridad necesitan entender su superficie de ataque **antes** que un atacante. AegisSOC unifica el escaneo defensivo, la inteligencia OSINT y la visualización en un único panel SOC: convierte hallazgos dispersos en un **grafo de ataque** comprensible, con rutas priorizadas y puntuación de riesgo.

## 💎 Beneficios

- **Visión de atacante, postura defensiva** — grafo de ataque con rutas y riesgo por nodo.
- **Inteligencia en tiempo real** — hallazgos en vivo a medida que avanza el escaneo.
- **OSINT integrado** — descubrimiento de superficie expuesta sin salir de la plataforma.
- **Lenguaje común** — mapeo a MITRE ATT&CK para priorizar y comunicar.
- **Control de acceso** — roles diferenciados para equipos de seguridad.

---

## ✨ Funcionalidades de alto nivel

| | |
|---|---|
| 🔴 **Grafo de ataque en tiempo real** | Visualización interactiva de hosts, servicios, vulnerabilidades y relaciones, con rutas de ataque y puntuación de riesgo. |
| 🌐 **Inteligencia OSINT** | Integraciones con fuentes públicas de OSINT para descubrir superficie expuesta (correos, infraestructura, certificados). |
| 📡 **Hallazgos en vivo** | Flujo en tiempo real desde el motor de escaneo al dashboard, con terminal de severidad por color. |
| 🔎 **Comprobaciones defensivas** | Familias de comprobaciones observacionales sobre cabeceras, cookies, TLS, CORS, exposición y configuración. |
| 🖥 **Dashboard SOC** | Indicador de riesgo, distribución por severidad, histórico de escaneos y alertas. |
| 🗺 **Inteligencia de infraestructura** | Mapa mundial de activos expuestos y visualización de cadenas de certificados. |
| 🔐 **Control de acceso por rol** | Roles diferenciados (administración, auditoría, solo lectura). |
| 🎯 **MITRE ATT&CK** | Mapeo de tácticas para contextualizar las rutas de ataque. |

---

## 📸 Vista del producto

> Maquetas representativas (sin datos reales).

| Dashboard SOC | Grafo de ataque |
|---|---|
| ![Dashboard SOC](screenshots/soc-dashboard.svg) | ![Grafo de ataque](screenshots/attack-graph.svg) |

**[▶ Demo en vivo](https://svetoslav1999.github.io/aegissoc-demo/)**

---

## 🧭 Casos de uso

- **Equipo azul (blue team)** — monitorización continua de la superficie de ataque propia.
- **Auditoría de seguridad** — evaluación observacional autorizada de activos.
- **Formación** — entorno seguro para entender grafos de ataque y OSINT.
- **Gestión de exposición** — descubrir y priorizar activos expuestos.

---

## 🛠️ Tecnología (alto nivel)

Aplicación web en tiempo real con un backend de servicios, motor de escaneo basado en *plugins* y visualización de grafos interactiva.

`Web en tiempo real` · `API de servicios` · `Motor de escaneo extensible` · `Grafo interactivo` · `OSINT`

> El detalle de implementación, módulos de escaneo, integraciones y arquitectura interna se mantiene privado de forma intencionada.

## 🧱 Arquitectura (simplificada)

```
Usuario (analista)
   ↓
Dashboard SOC (web)
   ↓
API de servicios + motor de escaneo
   ↓
Almacén de hallazgos + grafo
```

Ver [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) y [docs/FEATURES.md](docs/FEATURES.md).

---

## 🗺️ Roadmap

- [ ] Feed de inteligencia de vulnerabilidades (CVE)
- [ ] Análisis de hallazgos asistido por IA
- [ ] Generación de informes en PDF
- [ ] Descubrimiento de activos por rastreo web
- [ ] Soporte multi-workspace

---

## 📬 Contacto

¿Interesado en el producto? Abre un *issue* en este repositorio.

---

## 🔒 Código fuente

El código fuente de este proyecto es **privado**. Este repositorio muestra capacidades y experiencia **sin exponer la implementación** (motor de escaneo, integraciones, modelo de datos). Ver el [informe de seguridad del showcase](SHOWCASE_SECURITY_REPORT.md).

---

<div align="center">
<sub>Construido para equipos de seguridad. Úsalo de forma responsable y legal.</sub>
</div>
