# Arquitectura (vista simplificada)

> Vista **conceptual de alto nivel**. No representa la infraestructura real, los módulos de escaneo, las integraciones ni los detalles internos.

```
   ┌──────────────────┐
   │ Analista (SOC)    │
   └─────────┬────────┘
             │
   ┌─────────▼─────────┐
   │ Dashboard web      │
   │ (tiempo real)      │
   └─────────┬─────────┘
             │
   ┌─────────▼──────────────┐
   │ API + motor de escaneo  │
   │ (plugins extensibles)   │
   └─────────┬──────────────┘
             │
   ┌─────────▼─────────┐
   │ Hallazgos + grafo  │
   └───────────────────┘
```

## Principios de producto

- **Defensivo y observacional**: sin explotación ni modificación de estado remoto.
- **Autorización por allowlist**: solo objetivos autorizados.
- **Extensible**: nuevas comprobaciones se integran sin tocar el núcleo.
- **Tiempo real**: hallazgos y grafo se actualizan en vivo.

## Lo que NO se documenta aquí (intencionadamente)

- Módulos de escaneo y sus comprobaciones exactas
- Integraciones OSINT y clientes de API
- Tipos de nodo/arista y motor de grafo
- Esquema de datos y endpoints
- Configuración, claves y despliegue

> Mostrar el valor del producto sin mostrar cómo está construido.
