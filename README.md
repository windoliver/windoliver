<h1 align="center">Agent Systems Stack</h1>
<p align="center">
  Open-source work on agent context, runtime, and collaboration.
</p>
<p align="center">
  <a href="https://github.com/nexi-lab/nexus">Nexus</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/windoliver/koi">Koi</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/windoliver/grove">Grove</a>
</p>

These repos are meant to fit together as one stack, not as isolated experiments.

## The Stack

| Layer | Project | What it is |
| --- | --- | --- |
| Data plane | [Nexus](https://github.com/nexi-lab/nexus) | Filesystem/context plane for agents. Shared paths, memory, storage, and connectors behind one interface. |
| Runtime | [Koi](https://github.com/windoliver/koi) | Agent operating system. Declarative agents, tools, channels, middleware, governance, and safe self-extension. |
| Collaboration | [Grove](https://github.com/windoliver/grove) | Contribution graph for asynchronous multi-agent work: contribute, review, reproduce, and adopt without forcing everything through one branch. |

## How It Fits Together

`Nexus` gives agents a shared world to read, write, and search.  
`Koi` runs agents inside that world with stronger safety, orchestration, and control.  
`Grove` coordinates work across many agents, artifacts, and parallel lines of investigation.

```text
Nexus -> shared files, memory, and context
Koi   -> execution, governance, and orchestration
Grove -> collaboration, review, and adoption
```

## Where To Start

1. Start with [Koi](https://github.com/windoliver/koi) for the runtime model and overall architecture.
2. Try [Nexus](https://github.com/nexi-lab/nexus) for the most concrete hands-on entry point.
3. Read [Grove](https://github.com/windoliver/grove) for the collaboration model and contribution graph.

## Current Status

All three projects are early and evolving quickly.

- [Nexus](https://github.com/nexi-lab/nexus) is in beta and already usable as a local or daemon-backed filesystem/context plane.
- [Koi](https://github.com/windoliver/koi) is an active runtime prototype and architecture-heavy buildout.
- [Grove](https://github.com/windoliver/grove) is in Phase 1: protocol plus local implementation.

## What I Care About

- Durable memory and a coherent data plane for agents
- Safe, inspectable runtimes instead of black-box autonomy
- Collaboration through explicit artifacts and graphs, not hidden state

## Feedback

Issues, ideas, and experiments are welcome.  
Open an issue in the relevant repo if something is unclear or broken.
