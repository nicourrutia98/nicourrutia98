# Juan Nicolás Urrutia

### La memoria de un agente no debería vivir en la sesión de otro.

**Founder & CEO de [Opita Code](https://github.com/Opita-Code)** · Neiva, Huila, Colombia 🇨🇴
`Go` · `TypeScript` · `AWS` · `SQLite`

---

## 01 — La tesis

Un agente de IA sin memoria es una sesión que se cierra. Con memoria pero sin gobierno es un pasivo: recuerda lo que no debe, en el servidor de otro, y nadie puede probar qué hizo.

Construyo las dos piezas que faltan: **el sustrato donde la memoria vive** y **el juez que decide si lo que el agente produjo cumple lo que prometió**. El resultado es trabajo de IA auditable de punta a punta — no una demo que impresiona en una captura y no resiste una auditoría.

> **LLM-as-judge, no LLM-as-author.**
> El modelo propone. Un juez independiente compara el artefacto contra la promesa y emite veredicto. Si hay drift, se corrige. Si el juez no puede decidir, el caso sube a una persona.

## 02 — El sistema

```text
                        ┌─────────────────────────────┐
                        │         OPITA CODE          │
                        │ la memoria que te pertenece │
                        └──────────────┬──────────────┘
                                       │
           ┌─────────────┬─────────────┬─────────────┬─────────────┐
           │             │             │             │             │
      ┌────▼────┐   ┌────▼────┐   ┌────▼────┐   ┌────▼────┐   ┌────▼────┐
      │ KERNEL  │◄─►│  PEER   │   │  HANDS  │   │ METHOD  │   │   SDK   │
      │ memory  │   │research │   │ copilot │   │  OCTM   │   │  ocais  │
      └────┬────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘
           │
     ┌─────┬─────────────────────────────────────────────────────────────┐
     │ spec ──► artefacto ──► drift ──► reconciliación ──► publish       │
     └───────────────────────────────────────────────────────────────────┘
```

Cada pieza tiene un trabajo y ninguna hace el de otra: el **kernel** guarda y gobierna la memoria, el **peer** busca afuera, las **manos** tocan el navegador, el **método** valida lo que se produce y el **SDK** lo transporta.

## 03 — El loop

```text
spec ──► artefacto ──► drift ──► reconciliación ──► publish
```

Cada flecha es una decisión. La spec abre el trabajo; el artefacto lo materializa; el juez detecta el drift; la reconciliación documenta la diferencia entre la spec y el artefacto; el publish persiste el veredicto.

Tres veredictos. Ninguno es decorativo.

| Veredicto | Qué significa | Qué pasa |
| --- | --- | --- |
| `aligned` | El artefacto cumple la promesa | Se publica |
| `drift_detected` | El artefacto se desvió de la promesa | Se corrige y se vuelve a publicar — nunca se ignora |
| `needs_human` | El juez no puede decidir | Se detiene y el caso sube a una persona |

## 04 — Lo que está publicado

| Repositorio | Qué es | Stack | Licencia | Último push |
| --- | --- | --- | --- | --- |
| [`dark-memory-mcp`](https://github.com/Opita-Code/dark-memory-mcp) | Kernel MCP: memoria, gobernanza, research y vibe-flow en un solo set de herramientas | Go | ver repo | 2026-11-18 |
| [`dark-research-mcp`](https://github.com/Opita-Code/dark-research-mcp) | OSINT como peer del kernel: 13 intents sobre un binario | Go | MIT | 2026-11-13 |
| [`octm`](https://github.com/Opita-Code/octm) | El método de testing para código generado por IA: matriz de validación, 7 fases, guard de inyección | TypeScript | MIT | 2026-11-29 |
| [`ocais`](https://github.com/Opita-Code/ocais) | SDK de streaming para AWS Lambda, cero dependencias · npm `v3.0.1` | TypeScript | MIT | 2026-07-28 |
| [`sociedad-opita`](https://github.com/nicourrutia98/sociedad-opita) | Benchmark reproducible de simulación social en el dialecto opita del Huila | Python | ver repo | 2026-06-23 |

El runtime canónico —`opita-code`— es privado. Lo que se publica es lo que produce: el kernel, el método y las mediciones. La separación es deliberada: **se publica lo que alguien de fuera tiene una razón mecánica para instalar o para leer.**

## 05 — El método

OCTM no nació de una teoría. Nació de un README que mentía: decía que el repositorio era privado cuando ya era público, y contaba 29 casos cuando el selfcheck daba 37.

De ahí salió la regla que aplico a todo lo que escribo: **lo que un documento afirma de sí mismo se mide, o no se escribe.** En OCTM el README se genera desde los datos del repositorio —la tabla de intenciones, el árbol de ficheros, las cifras del guard— y el generador falla si el texto se desincroniza del código.

Tres separaciones que casi nadie hace:

- **La capa determinista de la capa juzgada.** Un test no opina; un juez sí. El juez se paga solo donde el test no alcanza.
- **La promesa del artefacto.** Un drift puede ser un defecto del código o de la spec. Antes de tocar el código, se lee la promesa.
- **La inyección de prompt como superficie de ataque.** Lo que entra al juez se escanea antes de juzgarlo.

MIT, en español y en inglés: [`Opita-Code/octm`](https://github.com/Opita-Code/octm).

## 06 — Firma

Construyo desde Neiva, Huila — sin contactos, sin capital, con disciplina diaria y herramientas gratuitas. **Si yo pude, tú también puedes.**

- Sitio — [opitacode.com](https://www.opitacode.com)
- LinkedIn — [in/nicourrutia98](https://www.linkedin.com/in/nicourrutia98)
- Correo — [dev@opitacode.com](mailto:dev@opitacode.com)
- Instagram — [@opita_dev](https://www.instagram.com/opita_dev)

---

<details>
<summary><strong>English</strong></summary>

### An agent's memory shouldn't live in someone else's session.

I build the substrate — memory, governance and verification — that makes AI agents auditable end to end. Founder & CEO of [Opita Code](https://github.com/Opita-Code), from Neiva, Colombia.

**The rule:** LLM-as-judge, not LLM-as-author. The model proposes; an independent judge compares the artifact against the promise and returns a verdict — `aligned`, `drift_detected`, or `needs_human`. Drift is fixed and re-published. When the judge can't decide, a human does.

**The system:** a kernel that stores and governs memory (`dark-memory-mcp`), an OSINT peer (`dark-research-mcp`), a real browser (`dark-copilot`), a testing method for LLM-generated code (`octm`), and a zero-dependency streaming SDK for AWS Lambda (`ocais`).

**Published:** the table above. Everything public is installable or readable; the canonical runtime stays private.

</details>

*Corte: 2026-11-29. La tabla sale de la API de GitHub; la fecha es el último push de cada repositorio.*
