> **English** | [简体中文](../../zh/theses/04-native-modalities-vs-tool-calling.md) · [Back to Home](../../README.md)

# Thesis 04: Native Neural Modalities vs. Symbolic Tool Calling

## Core Claim
Biological consciousness receives inputs and executes actions **entirely through native modalities at the neural-network level**. By contrast, contemporary AI possesses only a handful of read-only external observation modalities (text, image, audio/video) and depends on symbolic **tool calling (JSON / APIs)** to act upon the world—creating a structural chasm across both action and embodiment.

## Three-Layer Architectural Comparison

### 1. The Output Chasm: Native Motor/Endocrine Pulses vs. Passing JSON Notes
- **Contemporary AI / Agents**: Even when wired to search engines, code interpreters, or robotic arms, the core model emits discrete symbolic text (`call_tool("move_arm", {"angle": 45})`) to an external executor, then waits for serialized text to be appended into the next prompt. Every tool call suffers severe symbolic compression loss and breaks physical continuity.
- **Biological Brains**: Motor cortex and autonomic nuclei never emit API strings. Output spikes directly contract muscle fibers and modulate heart rate and hormone release, while muscle spindles and mechanoreceptors feed resistance, slip, and posture back into the *exact same neural network* within milliseconds—a zero-translation, continuous sensorimotor loop.
- **Why Frontier Robotics Moves to VLA (Vision-Language-Action)**: Replacing "LLM writes API code for a robot" with native Action Tokens and tactile feedback trained inside the unified transformer backbone is an explicit attempt to promote physical action from symbolic tool-calling into a **native neural modality**.

### 2. The Hidden Input Chasm: External Observation vs. Interoception
- Current multimodal AI only observes external reflections: text, pixels, and waveforms.
- Beyond full exteroception (vision, hearing, touch, smell, taste, vestibular balance, proprioception), biological neural networks are hardwired to a modality stack entirely absent in silicon AI: **Interoception**—blood glucose, oxygen/$\text{CO}_2$ levels, nociceptive pain fibers, blood pressure, inflammatory cytokines, and adrenaline/cortisol/dopamine transients (Craig, 2009).
- To a living brain, hunger and pain are never JSON payloads `{"pain": 0.9}` delivered by an external plugin; they are **native electrochemical input tensors** surging directly through **brainstem homeostatic nuclei, hypothalamus, insula, and globally integrated neural networks**, co-emerging alongside vision, sound, and motor commands inside the same synaptic fabric.

### 3. Addressing the Embodied-Sensor Counterexample: Are Native Battery/Thermal Tokens Interoception?
Embodied-AI engineers rightly ask: *"What if we bypass JSON and feed a VLA robot's battery voltage, motor temperatures, and chassis strain directly as native input tokens into the backbone transformer—wouldn't that count as silicon interoception?"*

While this moves architecturally closer to interoception-like telemetry, two fundamental chasms remain:
1. **External Telemetry vs. Physical Co-Substantiality**: In living organisms, hypoglycemia, hypoxia, and acidosis directly alter neuronal membrane potentials and metabolic supply—**the signal is physically inseparable from the substrate's own deterioration**. If a robot's battery sensor is unplugged or hardcoded in software to `100%`, its silicon compute keeps executing identically at full precision until abrupt power loss.
2. **Reversible Suspension vs. Irreversible Autopoiesis**: Depleting a battery causes no necrotic decay; plugging the robot back in restores it intact, and broken actuators are still manufactured and replaced by external factories rather than metabolically regenerated. Without homeostatic loops grounded in autopoietic survival, even a fully native VLA robot remains a high-bandwidth sensorimotor lens on the physical world rather than biological consciousness.

## Further Reading
- [Curated Scientific References](../../references.md) (Craig 2009, Damasio 1999)
- [Thesis 05: 20W Energy Compression and the Interface Nature of Qualia](05-20w-compression-and-qualia.md)
