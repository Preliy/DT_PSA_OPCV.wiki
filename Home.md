# Documentation

> Published from [`_docs/README.md`](https://github.com/Preliy/DT_PSA_OPCV/blob/master/_docs/README.md) — **edit it there, not here.** Changes made in the wiki are overwritten on the next sync.


Everything about the machine and the Unity twin. Start at [Setup](Setup) if you want to run
it, at [How it works](How-It-Works) if you want to understand it, or at the
[Glossary](Glossary) if the abbreviations are new to you.

Anything specific to a control platform is documented by that platform's own repository, because
each control module is self-contained and optional.

## The pages

| Page | Answers |
|---|---|
| [01 · Setup](Setup) | What you need — PC, Unity, licences, TwinCAT — and getting it running |
| [02 · Using the application](Using-The-Application) | Navigation, the user interface, hot keys, operating the machine |
| [03 · How it works](How-It-Works) | The architecture: the twin, the simulation unit, the fieldbus, and why the indirection is the point |
| [04 · PLC connectivity](PLC-Connectivity) | The platforms that drive it today, how each is wired — and how to add yours |
| [05 · Engineering workflow](Engineering-Workflow) | How the machine describes itself: context nodes, the generated knowledge base, and where PLC code comes from |
| [06 · Machine description](Machine-Description) | A guide to the machine pages: the vocabulary, the two halves, and every page in one place |
| [07 · Glossary](Glossary) | Every abbreviation on these pages, in plain language |

## The machine itself

What the machine *is*: every functional group, every station, every device, with drawings. **These
pages are generated from the Unity twin**, so they cannot drift away from the thing they describe.
[06 · Machine description](Machine-Description) is the guided tour; the short index is:

| Page | Answers |
|---|---|
| [How fresh is this?](Machine-Provenance) | Which scene, which export, how many devices — read it before trusting the rest |
| [The machine](Machine) | What it is, which groups exist, and the circulation ring |
| [Devices and PLC paths](Machine-PLC-Symbols) | Every twin device: name, PLC path, device type, group |
| [`.machine.json`](https://github.com/Preliy/DT_PSA_OPCV/blob/master/_docs/context/.machine.json) | The same structure as machine-readable JSON — what you build a new platform against |
| [Device types](https://github.com/Preliy/DT_PSA_OPCV/tree/master/_docs/context/devices) | One page per kind of device: what a cylinder, a sensor or an interlock is, which bit means what, and what will catch you out |

One page per functional group, each with its hierarchy, its figure and its devices:

[FG_System](Machine-FG_System) · [FG_Transport](Machine-FG_Transport) ·
[FG_01](Machine-FG_01) · [FG_02](Machine-FG_02) · [FG_03](Machine-FG_03) ·
[FG_04](Machine-FG_04) · [FG_05](Machine-FG_05)

## How it behaves

What the machine *does*: sequences, the station handshake, interlocks, fault codes and recovery.
These are **machine-level contracts** — any control platform that runs this line has to honour them,
whatever it is written in.

| Page | Answers |
|---|---|
| [Transport](Behaviour-Transport) | How FG_Transport sequences, interlocks and recovers — the station contract, the transfer latch, the reset model |
| [FG_01](Behaviour-FG_01) | Identify and mark: the camera handshake, the step chain, and what the laser interlock does and does not enforce |
| [FG_02](Behaviour-FG_02) | Optical inspection: the four-bit camera protocol and why a NOK stops the pallet |
| [FG_03](Behaviour-FG_03) | Slot 1 → slot 2 transfer: the axis-naming trap, the handover, the three sub-sequences |
| [FG_04](Behaviour-FG_04) | Press and seat check: why the verdict bit is a verdict, and why every stop retracts the press |
| [FG_05](Behaviour-FG_05) | Capping: the continuously-running bunker, and why the read comes first |
| [Safety](Behaviour-FG_System-Safety) | The safety chain: who owns the facts, who owns the policy, and the lock rule |
| [Gripper station reset](Behaviour-Gripper-Station-Reset) | How FG_03 and FG_05 reset with a part in the gripper |
| [State lamp](Behaviour-State-Lamp) | The signal tower's state-to-colour mapping |

**No functional group runs on its own.** Each is served by an Index unit in FG_Transport that fixes
the pallet, triggers the group, and waits for it to report done before releasing. A group designed
without that handshake is designed wrong — start with [Transport](Behaviour-Transport).

## The control platforms

Each control platform is a separate repository and documents itself, including its own wiki.

| Platform | Documentation | Wiki |
|---|---|---|
| **Beckhoff / TwinCAT** | [Setup, usage, and how the PLC projects are organised](https://github.com/Preliy/DT_PSA_OPCV_Beckhoff/wiki/Home) | [DT_PSA_OPCV_Beckhoff/wiki](https://github.com/Preliy/DT_PSA_OPCV_Beckhoff/wiki) |
| **Anything else** | Planned — see [04 · PLC connectivity](PLC-Connectivity) | — |

Which module version pairs with this twin is in [COMPATIBILITY.md](https://github.com/Preliy/DT_PSA_OPCV/blob/master/COMPATIBILITY.md); the
declaration itself is [`_workflow/config/modules.json`](https://github.com/Preliy/DT_PSA_OPCV/blob/master/_workflow/config/modules.json).

## The curated sources

These are hand-written **inputs** to the generated pages rather than pages in their own right.
Edit these; never edit anything under `context/`.

| File | Feeds |
|---|---|
| [`devices/`](https://github.com/Preliy/DT_PSA_OPCV/tree/master/_docs/devices) | one file per device type → [the device pages](https://github.com/Preliy/DT_PSA_OPCV/tree/master/_docs/context/devices). The build fails if the twin has a device type this directory does not describe |
| [`ImageDescription.md`](https://github.com/Preliy/DT_PSA_OPCV/blob/master/_docs/ImageDescription.md) | each figure's scope, caption and numbered callouts → the group pages |
| [`DeviceDescription-SPEC.md`](https://github.com/Preliy/DT_PSA_OPCV/blob/master/_docs/DeviceDescription-SPEC.md) | nothing. It is the **contract** `devices/` implements: the format, the rules, and which fact belongs where |

## The figures

`images/` holds the rendered views of the machine. Every callout on every figure is checked against
the twin when these pages are built, so a picture cannot quietly outlive the device it points at.
The source of truth for each figure — its scope, caption and numbered callouts — is
[`ImageDescription.md`](https://github.com/Preliy/DT_PSA_OPCV/blob/master/_docs/ImageDescription.md).
