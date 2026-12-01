# Bruno Catani

Senior AI and backend engineer in Brazil. I run open-weight models on local NVIDIA hardware and build the backend systems around them. Currently at SINNCTECH, a health-tech company serving Brazil's public health system (SUS).
[LinkedIn](https://www.linkedin.com/in/bruno-henrique-catani/) · [Email](mailto:brunohcatani@gmail.com) · [devartificial.pro](https://devartificial.pro) · [YouTube](https://www.youtube.com/@devartificial)

## Work

- **Local inference:** llama.cpp (including patches to its server), GGUF quantization, multi-GPU serving, OpenAI-compatible APIs.
- **Document AI:** a GPU pipeline that turns scanned hospital records into billing codes: OCR, page classification and LLM extraction.
- **Messaging backends:** a multi-tenant WhatsApp Cloud API platform on Kafka and MongoDB, and LLM agents that work through MCP tools.
- **Embedded vision (2019–2022):** computer vision and obstacle avoidance on NVIDIA Jetson boards in drones.

Most of this work is closed source.

## Fallout 4 VR

Native C++ extensions for a closed-source VR engine, built from reverse engineering: physics on the engine's Havok runtime, Direct3D 11 / HLSL rendering, and libraries other modders build on. [Demo video](https://www.youtube.com/watch?v=tPaIzmZ9P0o&t=113s).

| Project | What it is |
| --- | --- |
| [ROCK](https://github.com/brunocatani/ROCK) | Physics-based hands: finger, body and weapon collision, object grabbing, two-handed weapon handling. |
| [SCISSORS](https://github.com/brunocatani/SCISSORS) | NPC physics for ROCK: collision, wounds, physical melee, held NPCs and an active ragdoll. |
| [PAPER](https://github.com/brunocatani/PAPER) | Reload and weapon-cycling animations in VR, with the hands following the weapon. |
| [RPS Framework](https://github.com/brunocatani/RPS_Framework) | Native bindings, corrected VR memory layouts and checked engine operations as static libraries. |
| [CSAH-VR](https://github.com/brunocatani/CSAH-VR) | Experimental lighting, shadows and DLAA/DLSS. |
| [Collision Visualizer](https://github.com/brunocatani/CollisionVisualizerF4VR) | In-game Havok collision and physics-world viewer for mod developers. |
Also a contributor to [Fallout-4-VR-Body](https://github.com/rollingrock/Fallout-4-VR-Body). Every mod, with downloads and guides, is on [devartificial.pro](https://devartificial.pro).

## Stack

Python (FastAPI, Django) · C++ · llama.cpp · PyTorch · LangChain · PostgreSQL · MongoDB · Kafka · RabbitMQ · Celery · Redis · Docker · Linux · AWS · Azure
