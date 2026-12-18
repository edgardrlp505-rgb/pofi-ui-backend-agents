# POFI UI and Backend Agents

Graphical interface, UX, design system, mobile UI, backend, monorepo, photo-to-video and PDF-to-video agents.

Part of the POFI ecosystem by Cyclone / DJ LOPZY. One ecosystem for DJ, producer and radio.

## Agents

- `agents/ui_designer.py`
- `agents/ux_flow.py`
- `agents/design_system.py`
- `agents/mobile_ui.py`
- `agents/backend_builder.py`
- `agents/monorepo_builder.py`
- `agents/photo_video.py`
- `agents/pdf_video.py`

## Run

Each file is a self-contained uAgent (Fetch.ai uAgents, Agent Chat Protocol for ASI:One plus structured protocol). Deploy it as a Hosted Agent on Agentverse or run it locally:

```bash
pip install uagents
python agents/<agent>.py
```

## License

See LICENSE.txt.

POFI. One ecosystem for DJ, producer and radio.
