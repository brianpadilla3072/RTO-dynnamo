# RTO Dynnamo — Roadmap del Producto

> Basado en: reunión del 5 de marzo de 2026 + 2 videos del flujo operativo real.
> Cliente: taller de Revisión Técnica Obligatoria (RTO/VTV), Bahía Blanca.

---

## 1. Contexto y problema central

El taller opera con el sistema legado "Marino" (aplicación de escritorio) y procesos
completamente presenciales y en papel. Cada revisión genera 6 impresiones físicas.
Los certificados se dependen de una imprenta centralizada en Buenos Aires cuyo transporte
puede cortar operaciones en todo el sur del país.

**Objetivo del cliente:** digitalizar el primer eslabón del proceso (turno + caja)
para reducir la dependencia del papel, eliminar cuellos de botella humanos y habilitar
la autogestión tanto de clientes individuales como de flotas empresariales.

---

## 2. Actores del sistema

| Actor | Descripción |
|---|---|
| **Cliente individual** ("serialero") | Camionero o particular. Viene esporádicamente. Paga al contado. |
| **Cliente corporativo** ("Corpo") | Empresa con flota (Transener, Cargill, etc.). Necesita factura anticipada y cuenta corriente. |
| **Cajera / Administrativa** | Recepciona, verifica documentos, factura, cobra. Hoy hace todo esto manualmente. |
| **Técnico de línea** | Realiza la inspección. Actualmente elige el orden de atención (riesgo de parcialidad). |
| **Director / Gerente** | Visión macro, control y configuración del sistema. |
| **Sistema Marino** | Software legado de escritorio que controla la línea de revisión. El taller no puede prescindir de él. |
| **Sistema nacional RTO** | Plataforma web del gobierno con el historial de verificaciones por patente. |

---

## 3. Mapa completo de funcionalidades

### MÓDULO 1 — Portal de Autogestión (pre-visita del cliente)

**1.1 Reserva de turno online**
- Input: patente del vehículo
- Consulta historial en el sistema nacional RTO (API o scraping)
- Muestra datos de la última RTO: titular, tipo de carga, vencimiento
- Árbol de decisión obligatorio:
  - ¿Sigue haciendo carga peligrosa? (cambia plazo de validez hasta 6 meses)
  - ¿Factura al mismo titular que la última vez?
- Muestra disponibilidad real de turnos por día y por línea
- Permite seleccionar horario disponible
- Emite confirmación con código / QR de turno

**1.2 Pago anticipado online**
- Muestra el monto calculado según tipo de vehículo y tipo de carga
- Medios de pago disponibles: transferencia bancaria, Mercado Pago, tarjeta
- Verificación automática del comprobante de transferencia (webhook)
- Para clientes con **cuenta corriente**: registra deuda, genera factura anticipada (PDF)
- Estado final: `PAGADO` → habilita ingreso prioritario / `PENDIENTE` → paga en caja

**1.3 Notificación de vencimiento (CRM básico)**
- X días antes del vencimiento avisa al cliente por WhatsApp / mail
- Incluye link directo para sacar turno

---

### MÓDULO 2 — Check-in presencial (kiosk en la entrada)

**2.1 Tablet / kiosk en la entrada del taller**
- Cliente ingresa patente (teclado en pantalla o escanea QR del turno)
- Sistema detecta automáticamente si tiene turno y si ya pagó
- Tres flujos posibles:

| Situación | Flujo |
|---|---|
| Turno + pago online | Pasa directo. Sistema le indica la línea. |
| Turno + pago pendiente | Va a caja a pagar, luego el sistema le asigna línea. |
| Sin turno | Sistema verifica disponibilidad en tiempo real. Si hay lugar, cobra y asigna. Si no, informa espera estimada o próximo turno disponible. |

**2.2 Verificación de documentos**
- Lectura de cédula verde con cámara (QR o código de barras)
- Confirma titular del vehículo
- Detecta diferencias con datos de facturación previos → alerta a cajera

---

### MÓDULO 3 — Gestión de cola y asignación de líneas

**3.1 Motor de cola inteligente**
- Capacidad configurable por línea (ej: 4 revisiones/hora línea 1, 3/hora línea 2)
- Asignación automática: el sistema decide qué línea, sin intervención humana ni del técnico
- Lógica de asignación: round-robin o por tipo de carga
- Cuando una línea está al tope: bloquea y notifica al kiosk
- Diferencia entre **con turno** (prioridad) y **sin turno** (cola de espera)

**3.2 Display de cola (pantalla en el galpón)**
- Muestra los dominios/patentes llamados
- Indica a qué línea debe ir cada vehículo (LÍNEA 1 / LÍNEA 2)
- Indicador visual: verde = libre, rojo = ocupada
- Elimina la persona que actualmente ordena la fila afuera

**3.3 Control de capacidad diaria**
- El sistema bloquea la agenda cuando el día está completo
- Permite configurar reserva de capacidad para walk-ins sin turno

---

### MÓDULO 4 — Caja y Facturación

**4.1 Panel de caja para la administrativa**
- Busca vehículo por patente → trae datos pre-cargados de Marino
- Datos cargados: nombre/empresa, CUIT, condición IVA, tipo de carga, historial
- Permite editar si el cliente informa cambios (nuevo titular, nueva condición de carga)
- Genera Factura A (empresa) o Factura B (consumidor final)
- Registra el medio de pago y cierra la operación
- Imprime ticket + envía factura por mail/WhatsApp automáticamente

**4.2 Tipos de cliente y medios de pago**

| Tipo | Comportamiento |
|---|---|
| Individual (pago contado) | Cobra en el momento: efectivo, tarjeta, transferencia, link de pago |
| Corporativo (cuenta corriente) | Registra deuda, genera factura, no requiere pago inmediato |
| Condicional (revisión parcial) | Registra el estado, controla reingreso |

**4.3 Verificación de comprobantes de transferencia**
- El cliente muestra el comprobante → la cajera lo aprueba manualmente O
- Si pagó online: el sistema ya marcó `PAGADO` automáticamente

---

### MÓDULO 5 — Panel operativo (técnicos de línea)

**5.1 Vista del técnico**
- Solo ve los vehículos asignados a su línea, en el orden que el sistema define
- No puede elegir el orden ni saltearse un vehículo sin autorización
- Acciones: `Ingresó a línea` → `En revisión` → `Aprobado / Condicional / Rechazado`

**5.2 Roles y permisos**

| Rol | Acceso |
|---|---|
| Técnico | Solo su línea asignada |
| Cajera | Caja + facturación + cola |
| Supervisor | Puede override (saltear pasos con justificación registrada) |
| Director/Admin | Todo + configuración + reportes |

---

### MÓDULO 6 — Integraciones externas

**6.1 Sistema Marino (legado)**
- **Prioridad:** verificar con el equipo de Marino si existe API
- **Plan B:** automatización RPA (el sistema "mueve el mouse" en el escritorio de Marino para leer y escribir datos)
- Datos que necesitamos leer: historial de revisiones, datos de facturación previos, condicionales
- Datos que necesitamos escribir: resultados de la inspección (hoy se tipean manualmente)

**6.2 Sistema nacional RTO / DNRPA**
- Consulta de historial por patente para pre-completar el formulario de turno
- Verificación de titular (cédula verde digital o API DNRPA si existe)

**6.3 Pasarela de pagos**
- Mercado Pago o similar
- Generación de link de pago por WhatsApp
- Webhook de confirmación automática

**6.4 WhatsApp Business**
- Confirmación de turno con QR
- Recordatorio 24hs antes
- Aviso de vencimiento de RTO
- Envío de factura y certificado digital

---

### MÓDULO 7 — Reportes y control de gestión

**7.1 Reporte de caja (el más urgente para el director)**
- Quién pagó y quién no pagó por día
- **Cruce crítico:** quien pasó por la línea (registrado en Marino) pero no fue facturado → alerta de fuga de ingresos
- Estado de cuentas corrientes empresariales
- Cierre de caja diario (efectivo + posnet + transferencias)

**7.2 Reportes operativos**
- Revisiones por período: total, por tipo de carga, por línea
- Vehículos condicionales: pendientes de reinspección
- Capacidad utilizada vs. disponible por día
- Tiempos promedio por revisión

---

### MÓDULO 8 — Administración del sistema

**8.1 Configuración general**
- Precios por tipo de vehículo y tipo de carga
- Horario de atención y días hábiles
- Capacidad por línea (revisiones/hora)
- Datos fiscales del taller (CUIT, razón social, punto de venta)

**8.2 Gestión de usuarios**
- Alta/baja de operadores
- Asignación de roles

---

## 4. Flujos principales (user journeys)

### Flujo A — Cliente con turno y pago online (flujo ideal)

```
[Casa] Ingresa patente en la web
  → sistema trae datos de RTO anterior
  → confirma/modifica datos
  → elige turno disponible
  → paga online (Mercado Pago / transferencia)
  → recibe QR por WhatsApp

[Taller] Llega, escanea QR en el kiosk
  → sistema muestra: "LÍNEA 2 - Ingrese"
  → no pasa por caja
  → técnico lo atiende en el orden asignado
  → recibe factura digital por WhatsApp al salir
```

### Flujo B — Cliente sin turno (serialero que llega sin aviso)

```
[Kiosk] Ingresa patente
  → sistema detecta que no tiene turno
  → verifica disponibilidad en tiempo real
  → si hay lugar: lo registra, lo manda a caja
  → en caja: cajera confirma datos, cobra, emite factura
  → sistema asigna línea
  → display muestra su dominio
```

### Flujo C — Empresa con flota (cuenta corriente)

```
[Empresa] Accede al portal corporativo
  → carga la patente del camión a verificar
  → sistema trae datos, confirma tipo de carga
  → reserva turno
  → solicita factura anticipada (para mandársela a administración)
  → descarga PDF de la factura
  → el camionero llega al taller con el turno confirmado
  → en caja: cajera verifica que está en cuenta corriente → pasa directo
```

### Flujo D — Condicional (vehículo que debe reinspección)

```
[Kiosk] Ingresa patente
  → sistema detecta que es condicional pendiente
  → lo marca como reinspección (puede tener tarifa diferente)
  → asigna la misma línea u otra según configuración
  → cajera ve el estado en su panel
```

---

## 5. Fases de desarrollo

### Fase 1 — MVP: Turno + Cola + Caja básica

**Objetivo:** eliminar la fila humana y el proceso caótico de recepción.

- [ ] Web de reserva de turno (sin integración Marino en un primer momento)
- [ ] Kiosk/tablet de check-in en la entrada
- [ ] Motor de cola con asignación automática de línea
- [ ] Display de cola para el galpón
- [ ] Panel de caja: factura A/B, cobro en efectivo y posnet
- [ ] Panel del técnico: vista de su línea

**Resultado esperado:** el cliente llega, pone la patente en el kiosk, y el sistema le dice a qué línea ir. La cajera no tiene que ordenar la fila ni buscar papeles.

---

### Fase 2 — Pagos online + Autogestión

**Objetivo:** que el cliente llegue al taller con todo resuelto.

- [ ] Pago online previo (Mercado Pago / transferencia con webhook)
- [ ] Link de pago por WhatsApp para empresas
- [ ] Portal de cuenta corriente para clientes corporativos
- [ ] WhatsApp bot básico (turno, confirmación, vencimiento)
- [ ] Envío automático de factura digital

---

### Fase 3 — Integración con Marino + Digitalización

**Objetivo:** eliminar la doble carga de datos y el papel.

- [ ] Integración con Marino (API o RPA): leer historial, pre-completar formularios
- [ ] Integración con sistema nacional RTO para consulta por patente
- [ ] Certificados digitales (PDF firmado, enviado al cliente)
- [ ] Cruce automático: revisiones hechas en Marino vs. facturas emitidas (control antifuga)
- [ ] Reportes avanzados para el director

---

### Fase 4 — Escala multi-taller (visión a futuro)

**Objetivo:** llevar la solución a otros talleres del sistema.

- [ ] Arquitectura multi-tenant (cada taller tiene su instancia)
- [ ] Dashboard para cámaras (Santa Fe, Buenos Aires)
- [ ] Conectividad directa con sistema nacional (conectividad del gobierno)
- [ ] Módulo de ingreso automático de resultados de ensayos (frenos, pesos) desde las máquinas

---

## 6. Preguntas abiertas a resolver

| # | Pregunta | Prioridad |
|---|---|---|
| 1 | ¿El sistema Marino tiene API? ¿Documentación disponible? | CRÍTICA |
| 2 | ¿La web del sistema nacional RTO permite scraping o hay API oficial? | ALTA |
| 3 | ¿Qué tipos de vehículo maneja el taller y cuáles son los precios por tipo? | ALTA |
| 4 | ¿Qué pasarela de pago ya usa el taller o tiene preferencia? | ALTA |
| 5 | ¿El taller emite desde qué punto de venta AFIP? ¿Tiene facturación electrónica habilitada? | ALTA |
| 6 | ¿Cuántas empresas tienen cuenta corriente hoy? ¿Cómo es el proceso de alta? | MEDIA |
| 7 | ¿Cómo es el árbol de decisión completo de carga peligrosa? (Mati tiene el diagrama) | ALTA |
| 8 | ¿Qué hace el sistema con un condicional que vuelve? ¿Paga de nuevo? | MEDIA |
| 9 | ¿Hay posibilidad de instalar una pantalla en el galpón? ¿Con qué? | BAJA |
| 10 | ¿El taller tiene WiFi en toda la planta (galpón + oficina)? | MEDIA |

---

## 7. Stack tecnológico sugerido (a confirmar)

| Capa | Opción sugerida | Motivo |
|---|---|---|
| Frontend web / kiosk | Next.js (PWA) | Una sola base de código para web y tablet |
| Backend / API | Node.js + Express o NestJS | Ecosistema amplio para integraciones |
| Base de datos | PostgreSQL | Relacional, ideal para operaciones financieras |
| Pagos | Mercado Pago | Amplia adopción en Argentina |
| WhatsApp | Twilio for WhatsApp o WABA directo | Notificaciones y bot |
| Despliegue | Vercel (frontend) + Railway/VPS (backend) | Bajo costo inicial |
| Integración Marino | A definir según respuesta de la pregunta #1 | RPA si no hay API |

---

## 8. Notas del equipo de desarrollo

- **No presupuestar** hasta tener respuesta a la pregunta #1 (Marino API). La integración con el sistema legado puede cambiar significativamente el alcance.
- Arrancar **lo más chico posible**: la Fase 1 ya resuelve el problema que más duele (la fila, la asignación manual, la caja caótica).
- Pedir a Mati que comparta el árbol de decisión completo (el diagrama que hizo) para modelar la lógica correctamente.
- El director quiere ver resultados rápido. Un MVP funcional en el taller es la mejor demo para venderlo a otros talleres.
- Registrar siempre los overrides de supervisor: si alguien saltea un paso, tiene que quedar en el log.
