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
- To a living brain, hunger and pain are never JSON payloads `{"pain": 0.9}` delivered by an external plugin; they are **native electrochemical input tensors** co-emerging directly alongside vision, sound, and motor commands inside the same synaptic fabric.

### 3. Consequence for Machine Consciousness
Even if future VLA robots achieve native external vision, touch, and motor control, without native **interoceptive homeostasis modalities** anchored in irreversible bodily survival, the network remains a high-bandwidth sensorimotor lens on the external world rather than biological consciousness.

## Further Reading
- [Curated Scientific References](../../references.md) (Craig 2009, Damasio 1999)
- [Thesis 05: 20W Energy Compression and the Interface Nature of Qualia](05-20w-compression-and-qualia.md)
