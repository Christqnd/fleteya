# FleteYa: plataforma de fletes para Ecuador

Plataforma para pedir transporte de carga (camiones y camionetas) al estilo de las apps de movilidad: el cliente publica su flete, los conductores ofertan, se acepta un precio y el viaje se sigue en vivo hasta la entrega.

> **El código es privado.** Este repositorio muestra qué hace la plataforma, cómo está construida y algunas pantallas. Puedo enseñar el código en un proceso de selección.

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
flowchart TB
    subgraph apps["Apps Flutter"]
        direction LR
        cliente["📦 App de cliente"]
        conductor["🚚 App de conductor"]
    end
    admin["🖥️ Panel de administración<br/>Next.js 14 · React 18"]

    subgraph firebase["Firebase"]
        direction LR
        auth["Authentication<br/>login por SMS"]
        fn["Cloud Functions<br/>solicitar, ofertar, aceptar,<br/>avanzar, cancelar, calificar"]
        fs[("Cloud Firestore<br/>viajes, ofertas, chat,<br/>tarifas, usuarios")]
        rtdb[("Realtime Database<br/>ubicación en vivo")]
        st[("Storage<br/>documentos y fotos")]
        fn -- transacciones --> fs
    end

    apps --> auth
    apps -- "acciones del viaje" --> fn
    apps -. "escucha en tiempo real" .-> fs
    conductor -- "publica su posición" --> rtdb
    conductor -- "licencia, matrícula, SOAT" --> st
    admin -- "Admin SDK, lado servidor" --> fs
    apps --> maps["Google Maps"]
```

Las reglas que no deben depender del móvil (precio, quién toma el viaje, en qué orden avanza) viven en Cloud Functions y se ejecutan en **transacciones de Firestore**: si dos conductores aceptan el mismo flete a la vez, solo uno lo consigue.

### Ciclo de vida de un viaje

```mermaid
stateDiagram-v2
    direction LR
    [*] --> buscando_conductor: el cliente solicita
    buscando_conductor --> aceptado: se acepta un precio
    aceptado --> en_camino_recogida
    en_camino_recogida --> cargando
    cargando --> en_ruta
    en_ruta --> entregado
    entregado --> [*]: calificación mutua

    buscando_conductor --> cancelado
    aceptado --> cancelado
    en_camino_recogida --> cancelado
    cargando --> cancelado
    en_ruta --> cancelado
    cancelado --> [*]
```

Solo el conductor asignado puede avanzar el viaje, siempre al paso siguiente y sin saltos. El cliente o el conductor pueden cancelarlo mientras no haya terminado, y queda registrado quién lo hizo.

### Tres formas de fijar el precio

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant F as Cloud Functions
    participant D as Conductor

    C->>F: solicitarFlete
    Note over F: tarifa: precio según la cooperativa y el vehículo<br/>negociación: el cliente propone su precio<br/>cotización: sin precio, cotizan los conductores
    alt Tarifa o negociación
        D->>F: aceptarFlete
        F-->>C: Viaje aceptado al precio de tarifa o al propuesto
    else El conductor contraoferta
        D->>F: proponerPrecio
        F-->>C: Nueva oferta
        C->>F: responderOferta (aceptar)
        F-->>D: Viaje asignado y demás ofertas rechazadas
    end
```

| Parte | Tecnología |
|---|---|
| Apps móviles | Flutter y Dart (cliente y conductor) |
| Panel web | Next.js 14 y React 18 |
| Backend | Firebase: Authentication, Cloud Firestore, Realtime Database, Storage y Cloud Functions (Node.js) |
| Búsqueda por cercanía | GeoFire (geohash) para encontrar conductores dentro de un radio |
| Mapas | Google Maps |
| Desarrollo local | Emuladores de Firebase, sin depender de la nube |

## Pantallas

Panel de administración ejecutándose contra los emuladores de Firebase, con datos ficticios.

| | |
|---|---|
| ![Dashboard](capturas/01-panel.png) **Dashboard:** viajes por estado, documentos pendientes y tarifas | ![Monitoreo de viajes](capturas/02-viajes.png) **Monitoreo de viajes:** estado, vehículo, precio y conductor; se actualiza cada 5 segundos |
| ![Tarifas](capturas/03-tarifas.png) **Tarifas** por cooperativa, vehículo y zona: base, kilómetro, ayudante y espera | ![Documentos de conductores](capturas/04-documentos.png) **Documentos de conductores:** aprobar o rechazar licencia, matrícula y SOAT |

## Estado

Funciona de punta a punta contra los emuladores de Firebase. Quedan pendientes las piezas que dependen de credenciales e infraestructura externas: notificaciones push reales, pagos y facturación electrónica. El panel de administración todavía no tiene inicio de sesión propio, por lo que solo se usa en local.

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
