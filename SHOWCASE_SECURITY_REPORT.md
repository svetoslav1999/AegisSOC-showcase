# 🔐 Informe de seguridad del showcase — AegisSOC

**Fecha:** 2026-06-02
**Repositorio de origen:** privado
**Repositorio público:** `AegisSOC-showcase`
**Demo pública:** `aegissoc-demo` (GitHub Pages)

---

## Clasificación de riesgo de copia

| Nivel | **BAJO–MEDIO** ⚠️ |
|---|---|
| Justificación | El concepto (plataforma SOC con grafo de ataque + OSINT) es conocido en el sector y reproducible a nivel de idea. **Sin embargo**, el valor real —motor de escaneo, módulos de comprobación, integraciones OSINT, motor de grafo y modelo de datos— **no se publica**. Un tercero podría imitar la *idea* y la UI, pero no la implementación. Por tratarse de una herramienta de seguridad, se aplicó stripping reforzado. |

---

## Elementos eliminados respecto al repositorio privado

- ❌ **Código fuente** completo (backend, frontend, scanners, integraciones).
- ❌ **Snippet del sistema de plugins** y API de registro de scanners.
- ❌ **Lista exacta de módulos de escaneo** y qué comprueba cada uno (generalizada a "familias").
- ❌ **Tipos de nodo/arista** y diseño del motor de grafo.
- ❌ **Flujo de petición interno** (orquestación, pub/sub, broadcasting).
- ❌ **Clientes de integración OSINT** (Hunter/Censys) y manejo de claves.
- ❌ **Tabla `.env`**, nombres de variables, allowlist y secretos.
- ❌ **Quick-start**, comandos, URLs/puertos locales y scripts.
- ❌ **Árbol de ficheros** y estructura interna.
- ❌ **Comandos de tests** y detalles de despliegue (`docker-compose`).

## Elementos publicados (seguros)

- ✅ Propuesta de valor, beneficios y casos de uso.
- ✅ Funcionalidades a alto nivel (qué hace, no cómo).
- ✅ **Disclaimer de uso ético** (mantenido por responsabilidad).
- ✅ Mención de MITRE ATT&CK y OSINT como conceptos/integraciones.
- ✅ Maquetas SVG (dashboard y grafo) **sin datos reales**.
- ✅ Arquitectura conceptual de 4 cajas.

---

## Riesgos detectados y mitigación

| Riesgo | Mitigación |
|---|---|
| Que el material facilite construir una herramienta ofensiva | Solo se describe uso **defensivo/observacional**; se mantiene el disclaimer y no se publica ningún módulo de escaneo. |
| Fuga de capacidades OSINT explotables | Se mencionan integraciones a nivel de concepto; sin clientes, claves ni endpoints. |
| Datos reales en capturas | No hay capturas reales; se usan **maquetas SVG** con datos ficticios. |
| Secretos / claves / allowlist | No se copia ningún `.env` ni secreto. La demo es estática sin backend. |

---

## Nivel de exposición

- **Código:** nulo. · **Lógica de escaneo:** nula. · **Superficie de ataque de la demo:** nula (estática).
- **Datos:** ninguno real (maquetas).

## Posibilidad de ingeniería inversa

**Baja.** No hay artefactos del producto real ni descripción de comprobaciones que permitan replicar el motor de escaneo o las integraciones.

---

## Auditoría final

> *"¿Podría un desarrollador reconstruir este producto a partir de esta información?"*

**No.** Podría replicar la *idea* de un SOC con grafo de ataque, pero tendría que diseñar e implementar desde cero el motor de escaneo, las integraciones, el motor de grafo y el modelo de datos.

## Recomendaciones

- Mantener el repositorio de origen **privado**.
- No publicar nunca módulos de escaneo ni clientes de integración.
- Conservar el disclaimer de uso ético en todo material público.
- Si en el futuro se añaden capturas reales, anonimizar objetivos y hallazgos.
