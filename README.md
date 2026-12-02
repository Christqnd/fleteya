# FleteYa: plataforma de fletes para Ecuador

Plataforma para pedir transporte de carga (camiones y camionetas) al estilo de las apps de movilidad: el cliente publica su flete, los conductores ofertan, se acepta un precio y el viaje se sigue en vivo hasta la entrega.

> **El código es privado.** Este repositorio muestra qué hace la plataforma y cómo está construida. Puedo enseñar el código en un proceso de selección.

## Qué incluye

- **Login por SMS** con código de un solo uso.
- **Solicitud de flete** con tarifa fija, negociación o cotización, fecha programada, descripción y fotos de la carga.
- **Ciclo completo del viaje,** desde que el conductor acepta hasta la entrega.
- **Ubicación en vivo** del conductor en el mapa, **chat** entre cliente y conductor e **historial** de viajes.
- **Calificación mutua** al terminar.
- **Multi-cooperativa:** cada cooperativa o ciudad opera con su propia configuración.
- **Panel de administración:** indicadores, monitoreo de viajes, tarifas y aprobación de documentos de conductores.

## Arquitectura

```mermaid
flowchart LR
    cliente["App de cliente<br/>Flutter"] --> fb
    conductor["App de conductor<br/>Flutter"] --> fb
    admin["Panel de administración<br/>Next.js · React"] --> fb
    fb["Firebase<br/>Auth · Firestore · Storage"] --> fn["Cloud Functions<br/>lógica del negocio"]
    cliente --> maps["Google Maps"]
    conductor --> maps
```

| Parte | Tecnología |
|---|---|
| Apps móviles | Flutter y Dart (cliente y conductor) |
| Panel web | Next.js 14 y React 18 |
| Backend | Firebase: Authentication, Cloud Firestore en tiempo real, Storage y Cloud Functions |
| Mapas | Google Maps |
| Desarrollo local | Emuladores de Firebase, sin depender de la nube |

## Estado

Funciona de punta a punta contra los emuladores de Firebase. Quedan pendientes las piezas que dependen de credenciales e infraestructura externas: notificaciones push reales, pagos y facturación electrónica.

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
