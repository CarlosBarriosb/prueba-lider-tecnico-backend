# PSTA — Plataforma de Seguridad Transaccional Adaptativa

**Reto:** Líder Técnico Backend — Gestión del Fraude / Autenticación
**Camino MVP elegido:** Camino 1 — Arquitectura Profunda

## Tesis central

Los dos incidentes comparten una causa raíz: **dos dominios que no se comunican**. La Clave Dinámica no conoce el riesgo de la transacción que valida; el motor de fraude no puede endurecer la autenticación en tiempo real. PSTA hace que Riesgo y Autenticación **conversen por eventos**: Riesgo decide el *nivel de aseguramiento*, Autenticación decide el *factor concreto*, y el resultado de la autenticación retroalimenta el riesgo.

Esa separación —**Riesgo pide nivel, Auth elige factor**— es la decisión que sostiene los 8 entregables y la respuesta a los 5 escenarios.

---

## Índice de entregables

1. [Diseño de Dominio (DDD)](#1-diseño-de-dominio-ddd)
2. [Arquitectura](#2-arquitectura)
3. [Estrategia DevOps](#3-estrategia-devops)
4. [Infraestructura](#4-infraestructura)
5. [Observabilidad](#5-observabilidad)
6. [Seguridad](#6-seguridad)
7. [Resiliencia](#7-resiliencia)
8. [Estrategia (equipo, fases, soporte)](#8-estrategia)
9. [MVP — Camino 1: Arquitectura Profunda](#9-mvp--camino-1-arquitectura-profunda)

---

## 1. Diseño de Dominio (DDD)

### Mapa de Dominio


**Core** (la ventaja): `Risk Decisioning` y `Adaptive Authentication` — el lazo que faltaba.
**Soporte**: `Account Gate` (árbitro de bloqueos), `Device & Identity` (señal de dispositivo), `Session` (confianza intra-sesión).
**Genérico** (asumidos, ya existen en el banco): `Audit/Event Log`, `Notifications`.

Los contextos **no comparten base de datos**: la frontera es un **Published Language** de eventos. Regla clave del contrato: Riesgo habla de `requiredLevel` (nivel), **nunca de factores** — eso es lo que permite el fallback del E4 sin tocar Riesgo.

### Modelo de cada contexto (resumen táctico)

| Contexto | Aggregate raíz | Value Objects clave | Publica |
|---|---|---|---|
| **Risk Decisioning** | `RiskAssessment` | `RiskScore` (value+band), `Signal`, `PolicyVersion` | `RiskScored`, `AssuranceRequired`, `AccountBlockRequested` |
| **Adaptive Auth** | `AuthenticationCeremony` | `AssuranceLevel`, `Factor`, `FactorAttempt` | `AuthOutcomeRecorded`, `StepUpRequired` |
| **Account Gate** | `BlockedAccount` | `BlockReason`, `expiresAt` | `AccountBlocked` |
| **Device & Identity** | `TrustedDevice` | `DeviceFingerprint`, `TrustState` (UNKNOWN/LEARNING/TRUSTED) | `DeviceEnrolled` |
| **Session** | `SessionTrust` (event-sourced) | `TrustLevel` (tier) | `SessionTrustDowngraded`, `StepUpRequired` |

**Invariante transversal:** la traducción `score → band → nivel` vive **solo** en Risk. Ningún otro contexto reinterpreta el score crudo (evita el doble-evaluador que causó los incidentes).

---

## 2. Arquitectura

### Diagrama de Contexto (C4 nivel 1)


PSTA se integra con tres sistemas existentes: **BioCatch** (señal de comportamiento), **SAS FM** (scoring transaccional) y **Clave Dinámica** (OTP). No los reemplaza: los orquesta.

### Diagrama de Contenedores (C4 nivel 2)


| Componente | Tecnología | Rol |
|---|---|---|
| Servicios | Spring Boot WebFlux + Reactor | Reactivo, sostiene 8.000 req/s sin saturar threads |
| RabbitMQ (Reactive Commons) | Broker de eventos | El canal del lazo Risk↔Auth |
| Redis | Cache | Perfiles de riesgo y consultas de Account Gate. Los perfiles 360 se almacenan con TTL de 7200 segundos (2 horas) e invalidación por eventos relevantes (nuevo dispositivo, AccountBlocked, anomalías críticas o cambios de política). Los bloqueos se persisten primero en PostgreSQL y posteriormente se materializan en Redis para acceso de baja latencia. |
| PostgreSQL | Persistencia | Auditoría append-only (no repudio SFC) |

### Justificación del estilo (event-driven + borde síncrono) — trade-offs

| Gano | Sacrifico |
|---|---|
| Desacoplo Risk y Auth (atacan la causa raíz) | Consistencia eventual entre dominios |
| Escalo cada dominio por separado | Debugging distribuido más complejo |
| El lazo de retroalimentación es natural (eventos) | Necesito contract tests para no romper el contrato |

El **borde es síncrono** (la decisión auth de cara al cliente responde en <200ms leyendo cache), el **interior es asíncrono** (recálculo, correlación, bloqueos viajan por eventos). Lo mejor de los dos mundos: latencia baja donde el cliente la siente, desacople donde importa.

---

## 3. Estrategia DevOps

### Estrategia de ramas

Se adopta Trunk Based Development utilizando Azure Repositories.

- main siempre desplegable.
- ramas feature de corta duración.
- integración continua obligatoria.
- uso extensivo de Feature Flags para desacoplar despliegue y activación funcional.

Justificación:

Los dominios de Riesgo y Autenticación evolucionan de forma coordinada. Mantener ramas largas aumenta el riesgo de divergencia funcional y contractual.

### Revisión de código

Todo Pull Request requiere:

- mínimo 2 aprobadores.
- al menos un revisor distinto al autor.
- Sonar Quality Gate exitoso.
- análisis de vulnerabilidades sin hallazgos críticos.
- ejecución completa de pipelines.

Los cambios sobre eventos compartidos o contratos publicados requieren revisión cruzada entre dominios.

### Estrategia de pruebas

Unitarias:
- cobertura mínima 80%.
- JUnit 5.
- Mockito.

Integración:
- PostgreSQL.
- Redis.
- RabbitMQ.
- Integraciones externas.

Aceptación:
- validación de los cinco escenarios definidos por el reto.

E2E:
- validación completa del flujo Risk → Auth → Account Gate.

### CI/CD

Azure DevOps Pipeline:

Build
→ Unit Tests
→ SonarQube
→ Security Scan
→ Docker Build
→ Push Registry
→ Deploy Kubernetes/OpenShift
→ Smoke Tests

### Estrategia de despliegue

Canary + Feature Flags.

Debido a la criticidad transaccional, las nuevas reglas de riesgo se despliegan progresivamente:

1%
→ 5%
→ 25%
→ 50%
→ 100%

Monitoreando:

- latencia
- errores
- distribución de riesgo
- falsos positivos

Rollback automático ante degradación.

---

## 4. Infraestructura

### Alta Disponibilidad y DR


**3 zonas** (no 2): perder una deja el sistema al 66%, suficiente para sostener tráfico sin violar SLO. Pod anti-affinity por zona impide apilar réplicas. Pérdida de AZ = **capacidad degradada, no caída**: PostgreSQL gestionado promueve automáticamente réplica síncrona. (sin perder transacciones), pods renacen en B/C, HPA compensa.

**RTO/RPO por dominio** (no todo vale lo mismo):

| Dominio | RPO | RTO | Por qué |
|---|---|---|---|
| Account Gate | ≈0 | 5 min | Perder un bloqueo = dejar pasar fraude |
| Audit/Event Log | 0 | 5 min | No repudio SFC |
| Risk (scores) | ≤30 min | 15 min | Cacheados, reconstruibles |
| Auth (sesiones) | ≤5 min | 10 min | Perder sesión = re-login |

### Escalamiento

**HPA por el cuello de botella real:** Risk → latencia p99 (IO-bound); Auth → CPU 70% (cripto); Gate → RPS (stateless); Session → memoria 75% (acumula estado).

**Stateless vs stateful:** lo stateless **clona** pods; lo stateful **particiona** (sharding por clave) — clonar estado corrompe datos.

**Costo en pico** (8.000 req/s, 4× baseline): ~La capacidad se incrementa dinámicamente mediante HPA y nodos autoscalables. **instancias spot (-60%)**. El costo no escala 3× porque la capacidad incremental es efímera y barata; los datos quedan en on-demand.

### Plataforma de ejecución

La solución se despliega sobre Kubernetes/OpenShift utilizando contenedores Docker.

Todos los componentes de negocio son stateless y escalan horizontalmente mediante HPA.

Métricas de escalamiento:

- CPU > 70%
- Memoria > 75%
- Latencia p95
- Requests por segundo

Cada dominio escala independientemente según su patrón de consumo.

---

## 5. Observabilidad

### Herramientas

- Dynatrace como plataforma principal APM.
- Grafana para dashboards operativos.
- OpenTelemetry para trazabilidad distribuida.
- SonarQube para seguimiento continuo de calidad.

Dynatrace permite identificar degradaciones de rendimiento, dependencias lentas y trazabilidad completa entre dominios.

**Métricas de negocio:** tasa de éxito por factor, tiempo de decisión de riesgo (p95), falsos positivos de bloqueo.
**Métrica de integración (la estrella):** **loop latency** = tiempo entre que Risk publica el score y Auth lo consume. Si sube, los dominios se desincronizan — el termómetro de la causa raíz.

**Dashboard de guardia (5 métricas):**

| # | Métrica | Normal | Alerta |
|---|---|---|---|
| 1 | Risk latency p95 | <300ms | >350ms |
| 2 | Auth success rate | >99.5% | <98% |
| 3 | Loop latency | <200ms | >200ms |
| 4 | Bloqueos / 5min | 2–10 | >50 |
| 5 | % banda CRITICAL | ~2% | >5% |

**Logs (JSON).** Obligatorios: `timestamp, service, traceId, event, decisionId, band, latencyMs, policyVersion`. **Nunca loguear:** PII en claro, OTP, tokens. La cuenta va como hash.

**5 alertas críticas:** Risk latency (CRIT, on-call, 5min) · Auth fallando (CRIT, on-call, 5min) · Gate caído (CRIT, on-call+page, 2min) · Loop lag >30s (WARN, 15min) · Cola Rabbit >100K (WARN, 10min).

**Runbook (Gate caído):** page → verificar pods → si CrashLoop revisar dependencia (Redis/Postgres) y escalar → si transitorio reiniciar, si persiste rollback → 30 min sin solución escala a L3 → post-mortem actualiza runbook.

---

## 6. Seguridad

**Servicio-a-servicio:**
- **mTLS** entre todos los pods (sidecar Istio en OpenShift). Cada servicio con identidad X.509.
- **JWT con claims de servicio** para llamadas síncronas (Risk→Auth lleva `service`, `scope`).
- **API keys rotativas** para externos: BioCatch (90 días), SAS FM (30 días), en AWS Secrets Manager.

**Cifrado:**
- **Tránsito:** TLS 1.3 al borde, mTLS interno.
- **Reposo:** TDE en Postgres y Redis con KMS (rotación 90 días).
- **Nivel aplicación:** datos sensibles (score histórico, factor usado) con envelope encryption antes de persistir; clave privada solo en Secrets Manager.
### Gestión de vulnerabilidades

Todos los pipelines ejecutan análisis SAST y validación de dependencias vulnerables.

No se permite despliegue con vulnerabilidades:

- Critical
- High

Las excepciones requieren aprobación formal del equipo de seguridad.

---

## 7. Resiliencia

**Picos de tráfico:**
- **Rate limiting** distribuido implementado mediante Bucket4j y Redis.

Aplicado por:

- cliente
- canal
- tipo de operación

Las cuotas son parametrizables externamente sin requerir despliegues.
- **Saturación:** degradación controlada hasta un punto, luego **fail-fast** con 429 (no encolar infinito).
- **Load shedding:** se sacrifican primero las consultas (read-only) para proteger las transacciones de bajo riesgo.

**Dependencias caídas — fallback + timeout diferenciado:**

| Dependencia | Timeout | Fallback |
|---|---|---|
| Redis | 100ms | perfil reconstruido desde PostgreSQL (algo viejo pero válido) |
| SAS FM | 3s | modelo offline + reglas conservadoras |
| BioCatch | 2s | score comportamental conservador (+skepticism) |
| Clave Dinámica | 7s | circuit breaker → biometría/device por nivel |
| RabbitMQ | 500ms | spool a disco + reintento con backoff |

**Fallo de infraestructura (nodo K8s caído):** los pods se reprograman en otro nodo en <45s; el impacto en SLO es nulo si HPA tiene headroom. El estado vive en Redis/Postgres, no en el pod.

**Caos engineering (2 experimentos):**
1. **Pod-kill aleatorio** en Risk → validar recuperación <45s sin rechazar transacciones.
2. **Latencia inyectada en Redis** (+500ms) → validar que Risk cae a fallback y la latencia p99 no rompe el SLO.

---

## 8. Estrategia

### Equipo — 8 personas, un solo squad cross-funcional

Decisión central: **un equipo, no dos por dominio** — dos equipos recrean el muro que causó los incidentes.

| Rol | # |
|------|----|
| Líder Técnico | 1 |
| Backend Riesgo | 2 |
| Backend Autenticación | 2 |
| QA Automation | 1 |
| DevOps / SRE | 1 |
| Product Owner | 1 |

Total: 8 personas.

Arquitectura, Seguridad y UX participan como capacidades transversales compartidas por la organización y no como integrantes permanentes del squad.

**Anti-silos:** un backlog y una daily; propiedad compartida del contrato; rotación de pares entre dominios; contract tests que fallan el build si los dominios divergen.

### Fases (criterio de cierre = un escenario pasa en staging)

| Fase | Objetivo | Cierra cuando |
|---|---|---|
| 0 — Cimientos | Esqueleto de eventos + contrato | Un `RiskScored` viaja Risk→Auth validado por Pact |
| 1 — Camino caliente | Scoring síncrono + SILENT | **E1 pasa** (<1s, sin factor visible) |
| 2 — Score compuesto | Multi-señal + OTP + enroll | **E2 pasa** (device nuevo → OTP → LEARNING) |
| 3 — Streaming + bloqueo | Ventana deslizante + Gate | **E3 pasa** (bloqueo antes de T7) |
| 4 — Resiliencia | Breaker + fallback | **E4 pasa** (OTP cae, LOW/MEDIUM siguen) |
| 5 — Sesión | SessionTrust + step-up | **E5 pasa** (escala sin invalidar sesión) |
| 6 — Endurecimiento | SLOs + DR | 8.000 req/s sostenido; runbook ejecutado por otro |

Lógica de secuencia: **el contrato antes que la lógica**; el camino caliente (70%) antes que el streaming; la resiliencia después de la funcionalidad; los SLOs al final.

### Soporte

**Escalamiento:** L1 guardia (runbooks, acuse ≤5min) → L2 dominio (causa raíz, ≤10min) → L3 arquitectura (crisis, ≤5min P0). Rotación máx. 1 semana/persona por trimestre (anti-burnout).
**Conocimiento:** ADRs versionados (cada decisión vertebral con su porqué), runbooks probados por quien no los escribió, rotación de pares, post-mortems sin culpa que actualizan artefactos.

---

## 9. MVP — Camino 1: Arquitectura Profunda

### Alternativas evaluadas y decisiones

| Decisión | Alternativa descartada | Por qué la elegida |
|---|---|---|
| **Streaming (ventana deslizante)** | Batch cada 5 min | El batch fue la causa del Incidente 2 (47 min para detectar) |
| **Riesgo pide nivel, Auth elige factor** | Riesgo pide el factor directo | Permite fallback (E4) sin tocar Riesgo |
| **Event-driven + borde síncrono** | Todo síncrono / todo asíncrono | Latencia baja al cliente + desacople interno |
| **Account Gate como árbitro separado** | Bloqueo dentro de Risk o de Auth | Cierra las dos superficies (tx + auth) en un punto |
| **WebFlux/Reactor** | Spring MVC (thread-por-request) | Sostiene 8.000 req/s sin agotar el pool |

### Secuencia — flujo principal (E1, bajo riesgo)


### Secuencia — escenario de fallo (E4, Clave Dinámica caída)


### Escenario crítico (E3) — ataque por velocidad



El score escala **incremental** sobre la trayectoria de la cuenta en la ventana deslizante. Al cruzar CRITICAL en T6 (≈1:45), el Account Gate bloquea y cierra **las dos superficies**: ninguna transacción ni intento de login de esa cuenta se procesa. Detección antes de T7, bloqueo dentro del minuto 3.

---

## Los 5 escenarios — resumen

| # | Situación | Cómo lo resuelve PSTA |
|---|---|---|
| E1 | Bajo riesgo (70%) | Score LOW cacheado → SILENT, <1s, auditado igual |
| E2 | Device nuevo + monto medio | Score compuesto → MEDIUM → OTP → device a LEARNING |
| E3 | Velocidad (Incidente 2) | Ventana deslizante → CRITICAL en T6 → Gate cierra 2 superficies |
| E4 | Clave Dinámica caída (Incidente 1) | Breaker + fallback por nivel; CRITICAL no se degrada; recuperación half-open |
| E5 | Escalamiento intra-sesión | `SessionTrust` event-sourced; step-up por operación sin invalidar sesión |
