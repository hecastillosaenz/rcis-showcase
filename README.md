# RCIS · Resumen Clínico Interoperable Seguro

La información clínica de una persona suele quedar repartida entre instituciones que no se comunican. La pregunta del proyecto: **¿cómo equilibrar el acceso rápido a esa información con la privacidad y la seguridad?** Nuestra respuesta es una capa de resumen clínico, con control de acceso y auditoría, que no reemplaza a los sistemas existentes.

> **Proyecto académico** (Tópicos Especiales I, Universidad Tecnológica de Panamá, 2026). Usa solo datos sintéticos. No está afiliado a la Caja de Seguro Social ni al MINSA, no está certificado y no es para uso clínico.
>
> Este repositorio es una vitrina: no contiene el código.

![Portada del portal del paciente](capturas/portada.png)

## Qué hace

| Área | Capacidades |
|---|---|
| Atención | Expediente codificado con fuente, fecha y autor; lo de alto riesgo primero; historia clínica ampliada; riesgo orientativo |
| Acceso | Cuatro roles, segundo factor, dispositivo aprobado y acceso de emergencia con justificación |
| Derechos del paciente | Ver quién accedió, pedir correcciones, firmar consentimientos y delegar representación |
| Auditoría | Registro de solo adición, con hashes encadenados y sello firmado |
| Interoperabilidad | Resumen internacional del paciente (IPS) basado en HL7 FHIR R4 |
| Agenda | Reserva, reprogramación, cancelación y lista de espera |

## Capturas

### Lo que el médico debe saber primero
La prioridad la marca la persona que carga el dato, no el sistema.

![Resumen clínico priorizado](capturas/resumen.png)

### Riesgo orientativo
Cinco puntuaciones por reglas y una regresión logística de diabetes tipo 2 entrenada con datos sintéticos. No tiene validez clínica, y si faltan datos no calcula.

![Panel de riesgo calculado](capturas/riesgo.png)

### Agenda ordenada por prioridad
![Agenda del médico](capturas/agenda.png)

### El paciente ve quién entró a su expediente
![Accesos al expediente](capturas/accesos.png)

### El auditor verifica que nadie reescribió el registro
![Integridad del registro de auditoría](capturas/integridad.png)

## Arquitectura

```mermaid
flowchart LR
    U[Médico · Paciente<br>Administrativo · Auditor] --> W[Web<br>Vite + TypeScript]
    W --> A[API<br>Fastify + Zod]
    A --> P[(PostgreSQL)]
    A --> R[(Redis)]
    A --> I[Resumen IPS<br>HL7 FHIR R4]
```

- **Lenguaje:** TypeScript estricto sobre Node.js.
- **Protección de datos:** cifrado de columnas con AES-256-GCM y contraseñas con Argon2id.
- **Calidad y entrega:** Vitest, Newman, Burp Suite, GitLab CI y despliegue en Railway.
- **Pruebas unitarias:** 1,289 en 123 archivos, todas en verde al 4 de diciembre de 2026.

## Mi participación (Helio Castillo)

- **Product Owner** hasta el 17 de noviembre y **Scrum Master** desde el 12 de octubre.
- **Desarrollo en los Sprints 7 y 8:** historia clínica ampliada, agenda, acceso concedido por el paciente, integridad de la auditoría y riesgo orientativo.
- **Herramienta interna** para medir la calidad de cada sprint.
- **Uso de IA:** programé con Claude Code; 47 de mis 89 commits lo registran como coautor.

## Equipo

| Integrante | Participación |
|---|---|
| Helio Castillo | Product Owner, Scrum Master y desarrollo (Sprints 7 y 8) |
| María Goods | Desarrollo, seguridad y DevOps (Sprints 1 a 6) |
| Daniel Rivas | Líder de QA; Scrum Master hasta el 12 de octubre |
| Luis Zhong | Product Owner desde el 17 de noviembre y desarrollo del Sprint 9 |
| José Bustamente y Abdiel Abrego | Equipo desde el Sprint 7 |

## Estado y límites

- Sprints 1 a 8 cerrados. El trabajo de los Sprints 9 y 10 (documentos del paciente, enlaces con PIN, traslado, seguimiento y organizaciones) está integrado hasta el 27 de noviembre.
- La hipótesis del proyecto (que un médico obtiene un resumen confiable en menos de un minuto y por eso usaría la solución) **no está validada** con una prueba de usuarios documentada.
- No hay sincronización real entre instituciones ni servidor FHIR certificado.

---

**Helio Castillo** · [GitHub](https://github.com/hecastillosaenz) · [LinkedIn](https://linkedin.com/in/castillohelio)
