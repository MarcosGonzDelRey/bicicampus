# BiciCampus

Aplicación web de bicis y patinetes compartidos para el campus de Vera de la UPV, construida con un **sistema de agentes de IA** durante el **NTT DATA x UPV Agentic Engineering Hackathon** (1–3 de diciembre de 2026).

El reto del hackathon no era solo la aplicación, sino el **proceso de ingeniería con agentes** que la desarrolla. El producto final no contiene IA: la IA es la herramienta de construcción.

## Qué hace la aplicación

Tres roles, sin login (selector de usuario de demostración):

- **Usuario:** consulta estaciones y su disponibilidad, busca vehículos con filtros, reserva, desbloquea y devuelve bicis y patinetes. Paga tarifas con recargo por exceso, contrata bonos, consulta «Mi cuenta» y reporta incidencias.
- **Operario:** gestiona la cola de incidencias (avanzar estado, resolver y devolver el vehículo a servicio) y las tareas de rebalanceo y mantenimiento.
- **Gestor:** consulta el panel de flota, por ejemplo las estaciones con más salidas en los últimos 7 días.

Las reglas de negocio (reservas con caducidad, préstamos, importes, zonas de devolución) están en funciones puras, con el reloj inyectable y los importes en céntimos. Los errores de negocio devuelven `{ code, message }` con HTTP 409 o 422.

## Stack

Node 22, TypeScript estricto, Express 5, SQLite (`better-sqlite3`), React + Vite, Vitest y Supertest. Monorepo con npm workspaces (`apps/api`, `apps/web`).

## Cómo ejecutarlo

Requisitos: Node 22 o superior. En Windows, `better-sqlite3` se compila durante la instalación, así que hace falta el workload «Desarrollo para el escritorio con C++» de Visual Studio.

```bash
npm install
npm run seed     # crea la base de datos SQLite local
npm run dev      # API en :3001 y web en :5173
```

Abre http://localhost:5173. Otros comandos: `npm test` (tests de todos los workspaces) y `npm run build`.

## El sistema de agentes

Un flujo por puertas humanas, que convierte épicas en código verificado. Cada tarea va a la pieza más barata que la resuelva bien: script, skill o subagente.

1. Un script descarga la épica y un **agente analista** la convierte en historias de usuario con criterios Gherkin.
2. Se publican como issues de GitHub. La skill `/spec` crea el change de **OpenSpec** y los tests en rojo. **Puerta humana:** una persona aprueba la spec.
3. La skill `/implementar` escribe el código hasta que los tests pasan, sin tocarlos.
4. Un script verifica la trazabilidad criterio ↔ test y un **agente revisor** independiente emite un veredicto. **Puerta humana:** una persona fusiona el PR.
5. Al cerrar cada épica, un **agente auditor de seguridad** revisa el código.

Los cambios de requisitos no parchean código: entran como nuevos changes de OpenSpec que modifican las specs.

| Pieza | Dónde |
|---|---|
| 3 subagentes (analista, revisor, auditor de seguridad) | `.claude/agents/` |
| 14 skills (flujo, OpenSpec, reglas de dominio, memoria) | `.claude/skills/` |
| Scripts de publicación, verificación e informes | `scripts/` |
| Diseño del sistema | `docs/sistema-agentes.md` |
| Decisiones de arquitectura (ADR) | `docs/decisiones.md` |
| Specs (fuente de verdad) | `openspec/specs/` |
| Informes de revisión y seguridad | `docs/qa/` |
| Trazabilidad regla → spec → test → commit | `docs/indice-reglas.md` |

**Resultado:** 29 historias de usuario implementadas y fusionadas, con 283 tests enlazados a su criterio de aceptación (`[US-n] CAk`), y 2 cambios de requisitos absorbidos mediante specs.

## Equipo

Proyecto desarrollado en equipo. Consulta la pestaña *Contributors* de GitHub para ver a todas las personas que participaron.
