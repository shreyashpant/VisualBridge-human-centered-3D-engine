# VisualBridge — Human-Centred Generative 3D Visual Learning Engine

**Live Interactive Prototype:** [https://lovable.app](https://lovable.app)

## Overview
VisualBridge is an AI-assisted, human-supervised visual learning architecture designed to convert dense 250–350 word educational excerpts into structured, verified 60–90 second 3D visual walkthroughs. 

Unlike "one-click" text-to-video tools that frequently hallucinate causal relationships, overcrowd screens with text, or flatten cultural nuances, VisualBridge enforces a mandatory **Human Control Gate** and generates an automated **Edit Audit Trail** prior to 3D rendering.

## System Architecture

```text
[ Educator Input (Lovable UI) ]
            │
            ▼ (POST JSON via HTTPS Tunnel)
[ Workflow 1: n8n Beat Architect + Gemini API ]
  • Decomposes dense text into 4–6 causal visual beats
  • Enforces strict <8-word caption limits & pacing holds
  • Flags causal/cultural risks for human inspection
            │
            ▼
[ Interactive Human Control Gate ]
  • Educator edits captions, corrects causal logic, and sets cognitive pauses
            │
            ▼ (POST Original + Edited JSON)
[ Workflow 2: n8n Governance & Diff Audit Engine ]
  • Computes field-level diffs across Clarity, Accuracy, and Pacing
  • Generates timestamped Human-Verified Render Manifest
```

## Key Technical Components
1. **Structured Beat Decomposition (`1_generate_beats_workflow.json`):** Orchestrates LLM narrative parsing using strict JSON schema enforcement to isolate cause-and-effect sequences and generate paired comprehension checks.
2. **Human Control Gate & Audit Logging (`2_human_audit_gate_workflow.json`):** A deterministic JavaScript diff engine that compares raw AI outputs against educator-approved revisions, logging every human intervention (`CLARITY`, `ACCURACY`, `PACING`) before 3D scene assembly.
3. **3D Visual Assembly Pipeline:** Modular isometric scene construction in Blender EEVEE paired with AI-assisted 3D asset generation (Tripo 3D / Krikey AI) for rapid, repeatable educational explainers.

## Author
**Shreyash Pant** — Computer Science (BTech), Computer Animation (MA), AI & Digital Transformation (MBA).
