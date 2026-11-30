# Bruno Catani

Senior Software Developer & AI Engineer, Brazil. Outside my day job, I reverse-engineer Fallout 4 VR and build physical interaction, weapon animation, graphics, and developer tools.

[Documentation and guides](https://devartificial.pro) · [Mods and downloads](https://devartificial.pro/docs/rps-stack) · [YouTube](https://www.youtube.com/@devartificial)

---

## Fallout 4 VR

My work brings physical hands, object and weapon interaction, physical NPCs, animated reloads, climbing, and usable menus to the Commonwealth. The shared APIs and engine libraries let other modders build on that work.

<table>
  <tr>
    <th width="50%">ROCK</th>
    <th width="50%">PAPER</th>
  </tr>
  <tr>
    <td><a href="https://www.nexusmods.com/fallout4/mods/108881"><img src="https://raw.githubusercontent.com/brunocatani/ROCK/main/public/ROCK.png" width="100%" alt="ROCK: a glowing green rock on an orange background"></a></td>
    <td><a href="https://www.nexusmods.com/fallout4/mods/108883"><img src="https://raw.githubusercontent.com/brunocatani/PAPER/main/.github/assets/paper-nexus.png" width="100%" alt="PAPER: a paper-crafted pistol on a teal background"></a></td>
  </tr>
</table>

<p align="center">
  <a href="https://www.youtube.com/watch?v=tPaIzmZ9P0o&t=113s"><strong>Watch ROCK in action &rarr;</strong></a>
</p>

### Released mods

Install the player downloads from Nexus Mods; SCISSORS is on its GitHub releases page. The GitHub repositories contain source code and developer setup instructions, and [devartificial.pro](https://devartificial.pro) has the guides for every mod.

| Project | What it does | Links |
| --- | --- | --- |
| **ROCK** | Physical hands, finger/body/weapon collision, object grabbing, distant pulls, two-hand weapon handling, hand switching, grenades, and shoulder storage. | [Nexus](https://www.nexusmods.com/fallout4/mods/108881) · [Source](https://github.com/brunocatani/ROCK) |
| **PAPER** | Restores visible reload and weapon-cycling animations. Hands follow the weapon's animations while ROCK handles its VR pose. | [Nexus](https://www.nexusmods.com/fallout4/mods/108883) · [Source](https://github.com/brunocatani/PAPER) |
| **SCISSORS** | NPC interactions for ROCK: hands and weapons collide with NPCs, every hit leaves a wound and blood, blades stab and cut, melee is physical, and nearby NPCs become bodies you can push, hold and lead. | [Download](https://github.com/brunocatani/SCISSORS/releases/latest) · [Source](https://github.com/brunocatani/SCISSORS) · [Guide](https://devartificial.pro/docs/rps-stack/scissors) |
| **ROCK Wall Climbing** | Grab walls with either hand, climb, push off, and attempt ledge jumps using ROCK's surface interaction. | [Nexus](https://www.nexusmods.com/fallout4/mods/108940) · [Source](https://github.com/brunocatani/ROCK_wall_climbing) |
| **RPS UI Framework** | Shared world-space panels, stereo composition, and controller input for VR menus. Its input works independently of ROCK. | [Nexus](https://www.nexusmods.com/fallout4/mods/108951) · [Source](https://github.com/brunocatani/RPS_UI_Framework) |
| **RobCo PALM** | Configurable wheel menu for equipment, consumables, gestures, mod settings, and an item spawner. Uses RPS UI; ROCK adds physical interactions. | [Nexus](https://www.nexusmods.com/fallout4/mods/108954) · [Source](https://github.com/brunocatani/RobCo_PALM) |

### Developer packages

| Project | Availability | What it provides |
| --- | --- | --- |
| **[RPS Framework](https://github.com/brunocatani/RPS_Framework)** | Released | FO4VR native bindings, corrected VR layouts, and checked engine operations through the `RPS::Addresses` and `RPS::Runtime` static libraries. [Guide](https://devartificial.pro/docs/rps-framework). |
| **[RPS SDK](https://github.com/brunocatani/RPS_SDK)** | Public source | Consumer headers, API references, and buildable examples for ROCK, PAPER, and RPS UI. [Guide](https://devartificial.pro/docs/rps-sdk). |

### Tools and ongoing work

| Project | Status | What it does |
| --- | --- | --- |
| **[Collision Visualizer F4VR](https://github.com/brunocatani/CollisionVisualizerF4VR)** | Released | Havok collision and physics-world visualization inside Fallout 4 VR for mod development. |
| **[nifskope-cli](https://github.com/brunocatani/nifskope-cli)** | Fork | NifSkope with headless CLI and MCP support for NIF workflows. |
| **[CSAH — Community Shaders at Home](https://github.com/brunocatani/CSAH)** | In development | Experimental lighting, materials, shadows, god rays, and DLAA/DLSS for Fallout 4 VR. |
| **[PAPER Toolkit](https://github.com/brunocatani/PAPER_Toolkit)** | Experimental | Personal development tools for weapon-part motion and physical reload experiments. Not intended for normal gameplay. |

---

## Also, the day job

Senior Software Developer & AI Engineer, Brazil. Python/C++ backend, LLM agent systems, and WhatsApp-scale integrations.

**Stack:** Python · C++ · TypeScript · PyTorch/LangChain · AWS/Azure

<sub>[LinkedIn](https://www.linkedin.com/in/bruno-henrique-catani/) · [Email](mailto:brunohcatani@gmail.com)</sub>
