# Entregable 2

## Escenario 1 — Transacción habitual de bajo riesgo

### Pregunta 1: ¿Cómo determina el sistema que es bajo riesgo y qué señales usa? ¿Dónde reside esa lógica?

La clasificación de riesgo no la realiza Auth, sino el dominio de Riesgo (**Risk Decisioning**). Auth se limita a consumir esa decisión, evitando duplicar lógica y repetir el problema que generó incidentes previos.

El scoring se encuentra en el aggregate **RiskAssessment**. Para este flujo, el cálculo es síncrono sobre un perfil precalculado en Redis (perfil 360 del cliente). No se recalculan modelos en línea; se consulta un estado ya preparado.

Las señales consideradas son:

- Dispositivo conocido (`deviceFingerprint` en estado `TRUSTED`).
- Comportamiento consistente según BioCatch.
- Contexto coherente (horario, ubicación, monto bajo).
- Cuenta sin bloqueos (**Account Gate**).

Estas variables producen un score entre **0.10 y 0.20 (LOW)**.

La decisión clave del diseño es separar el cálculo pesado (asíncrono) del consumo rápido (síncrono en caché).

### Pregunta 2: ¿Qué factor aplica y cómo se protege la latencia?

Se aplica el factor **SILENT**, sin interacción del usuario.

La latencia se protege mediante:

- Lectura desde Redis en lugar de almacenamiento persistente.
- Modelo no bloqueante (WebFlux/Reactor) para alta concurrencia.
- Ausencia de llamadas a servicios externos.

Todo el flujo se mantiene bajo **200 ms p99**.

El flujo mayoritario nunca paga el costo de cálculos complejos.

### Pregunta 3: ¿Qué queda auditado?

Se registran dos eventos en un log append-only:

- `RiskScored`: score, señales y versión de política.
- `AuthOutcomeRecorded`: factor usado y resultado.

Esto garantiza trazabilidad completa sin exponer PII.

*"Sin fricción" no significa "sin registro": cada decisión queda justificable.*

---

## Escenario 2 — Dispositivo desconocido con transferencia media

### Pregunta 1: ¿Cómo se detecta el dispositivo desconocido?

La detección proviene del dominio de **Device & Identity**.

El sistema clasifica el dispositivo como:

- `TRUSTED`
- `LEARNING`
- `UNKNOWN`

comparando la huella contra el histórico.

En este caso: **UNKNOWN**.

No es una señal binaria, sino un componente del score:

| Factor | Incremento |
|----------|----------|
| Base cliente | 0.15 |
| Dispositivo desconocido | +0.25 |
| Ubicación inusual | +0.15 |
| Monto alto | +0.10 |

**Resultado:** ~0.65 (**MEDIUM**).

El diseño evita decisiones basadas en una sola señal.

### Pregunta 2: ¿Cómo se traduce el score en factor?

Se separan responsabilidades:

- Riesgo define el nivel (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`).
- Auth selecciona el factor concreto.

Ejemplo:

```text
MEDIUM → OTP (Clave Dinámica)
```

Esto permite fallback sin modificar la lógica de riesgo.

### Pregunta 3: ¿Cómo se registra el dispositivo aprendido?

El dispositivo pasa a estado **LEARNING**, no a **TRUSTED** inmediatamente.

Se registra:

- Resultado de autenticación.
- Evento de enrolamiento con hash del dispositivo.

El estado evoluciona a `TRUSTED` solo tras comportamiento consistente.

Esto evita compromisos permanentes con un único acierto.

---

## Escenario 3 — Ataque de velocidad

### Pregunta 1: ¿Cómo se detecta?

Se pasa de ventanas batch a streaming con ventana deslizante de **5 minutos por cuenta**.

Se analizan:

- Número de transacciones.
- Diversidad de destinos.
- Suma y patrón de montos.

Las señales (velocidad, fan-out, evasión de umbral) incrementan el score progresivamente.

### Pregunta 2: ¿Cómo evoluciona el score?

El modelo es incremental (**O(1)**), no recalculado.

El score sube progresivamente hasta superar el umbral **CRITICAL** alrededor de la sexta transacción (~1:45).

La séptima ya es bloqueada.

Esto permite prevención temprana y trazabilidad de la escalada.

### Pregunta 3: ¿Cómo se aplica el bloqueo?

El **Account Gate** actúa como único punto de control.

Cuando se alcanza `CRITICAL`:

- Se bloquean transacciones antes de procesarse.
- Se bloquea autenticación de nuevas sesiones.

El bloqueo es centralizado, con expiración y trazabilidad completa.

---

## Escenario 4 — Indisponibilidad de Clave Dinámica

### Pregunta 1: ¿Cómo se detecta la falla?

Auth implementa un **Circuit Breaker** que distingue:

- Fallos de infraestructura (timeout, errores).
- Fallos de negocio (OTP incorrecto).

El breaker abre por latencia o tasa de error, no por errores de usuario.

Esto permite detección en segundos.

### Pregunta 2: ¿Cómo opera el fallback?

El fallback respeta el nivel de aseguramiento:

| Nivel | Acción |
|---------|---------|
| LOW | SILENT |
| MEDIUM | Factor alternativo equivalente |
| HIGH | Equivalente obligatorio o rechazo |
| CRITICAL | Escalamiento |

Nunca se reduce el nivel de seguridad; solo cambia el mecanismo.

### Pregunta 3: ¿Cómo se recupera el sistema?

- Recuperación gradual (*half-open*).
- Validación con tráfico controlado.
- No se invalidan sesiones activas.

Las nuevas operaciones vuelven al flujo normal; las existentes expiran naturalmente.

---

## Escenario 5 — Escalamiento de riesgo en sesión

### Pregunta 1: ¿Cómo se modela la confianza de sesión?

Se utiliza un aggregate **SessionTrust** (*event-sourced*), con:

- Value Object para el nivel.
- Eventos para cambios.

Esto permite trazabilidad completa de la evolución del riesgo.

### Pregunta 2: ¿Cómo se correlacionan eventos?

Por `sessionId`, usando una ventana de correlación intra-sesión.

El cambio de comportamiento se evalúa como secuencia, no como eventos aislados.

Ejemplo:

```text
Cambio de celular
      ↓
Transferencia alta
```

### Pregunta 3: ¿Quién decide el step-up?

- Riesgo define el nivel requerido.
- Auth ejecuta el factor.

Ejemplo:

- Transferencia media → sin reautenticación.
- Cambio de celular → degrada sesión.
- Transferencia alta → step-up obligatorio.

El sistema responde de forma adaptativa, sin invalidar la sesión completa innecesariamente.
