# Hardware Circuit Visualizer — a Claude Skill that turns a photo of electronics parts into a live 3D circuit

**A free [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for makers, students and teachers.** Also works with ChatGPT, Gemini and other AIs ([how](#chatgpt-gemini-copilot-deepseek-and-other-chat-ais)).

Take a photo of your parts — a Raspberry Pi, a stepper driver, a motor, a power supply — and send it to Claude. You get one interactive 3D page that shows how the circuit works:

- ✅ **See-through layers:** whole bench, logic loop, motor loop, inside the Pi, inside the driver (H-bridges, sequencer), inside the motor (coils, N/S pole faces, rotor, gearbox).
- ✅ **Power switch and live current flow:** glowing particles show where current goes, in conventional or electron direction.
- ✅ **Commands you can send:** EN, DIR, STEP pulses. Live values, MOSFET states and a timing chart follow one model.
- ✅ **Wiring from datasheets, not guesses:** the skill reads the part markings and takes every pin from the datasheet.
- ✅ **Fast and token-light:** the 3D engine ships with the skill. For each photo Claude writes only a ~40-line scene file.

**▶ [Live demo: Raspberry Pi 5 + TMC2208 + NEMA 17 stepper](https://pruthvirajshinde2468-source.github.io/claude-hardware-circuit-visualizer-skill/stepper-circuit.html)** · **[3D circuit lab — paste a scene from any AI](https://pruthvirajshinde2468-source.github.io/claude-hardware-circuit-visualizer-skill/circuit-lab.html)**

[![3D circuit lab: Raspberry Pi 5 + TMC2208 driver + NEMA 17 stepper, power on, current flowing](docs/img/preview.jpg)](https://pruthvirajshinde2468-source.github.io/claude-hardware-circuit-visualizer-skill/stepper-circuit.html)

## Install

Current version: **v1.0.0**. See [CHANGELOG.md](CHANGELOG.md).

### Claude.ai (web, desktop and mobile app)
1. Download **`hardware-circuit-visualizer-v1.0.0.zip`** from the [Releases](../../releases) page (or zip the `skills/hardware-circuit-visualizer` folder yourself).
2. In Claude, open **Settings → Customize → Skills → Add → Upload skill** and pick the zip.
3. Send a photo of your parts and ask: *"How do these work together? Show me in 3D."*

### Claude Code
```bash
git clone https://github.com/pruthvirajshinde2468-source/claude-hardware-circuit-visualizer-skill.git
cp -r claude-hardware-circuit-visualizer-skill/skills/hardware-circuit-visualizer ~/.claude/skills/
```

### ChatGPT, Gemini, Copilot, DeepSeek and other chat AIs
Paste [`portable/HARDWARE-CIRCUIT-VISUALIZER-PROMPT.md`](portable/HARDWARE-CIRCUIT-VISUALIZER-PROMPT.md) into a Custom GPT, a Gem, or the first message of a chat. Then send your photo. The AI writes a short scene JSON. Paste it into the **[3D circuit lab](https://pruthvirajshinde2468-source.github.io/claude-hardware-circuit-visualizer-skill/circuit-lab.html)** and press **Build 3D**. The page link then holds the whole model, so you can share it.

### Coding agents (OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot)
`skills/hardware-circuit-visualizer/SKILL.md` uses the open Agent Skills format. Copy the folder into the agent's skills folder (for example `~/.codex/skills/` or `.agents/skills/`).

## Parts library

Raspberry Pi 5, TMC2208 (BTT V3.0), NEMA 17 with planetary gearbox, DC supply, resistor. Any other part (sensors, LEDs) is shown as a labelled closed box with its real pins. New parts are welcome as pull requests.

Explore the A4988 (ET QFN) and DRV8825 (PWP HTSSOP) in the [package example](skills/hardware-circuit-visualizer/circuit3d/scenes/driver_packages.json). Select a pin or open an inside view. These are unpowered IC models. Check the datasheet for your carrier board separately.

```bash
cd skills/hardware-circuit-visualizer/circuit3d
python build.py scenes/driver_packages.json drivers.html
```

## Known limits

- **Simplified motor:** the rotor is drawn with 2 poles (a real NEMA 17 has 50 teeth). The page marks this. Step angles and currents still come from the real model.
- **Needs internet:** the page loads three.js from a CDN.
- **For learning only:** check pin names on your real boards before you connect them. Do not connect or disconnect a motor while the driver has power.

## Sister skill

To learn the theory (control, GNC, physics, electronics, medicine) with a physical meaning for every equation, use **[STEM Tutor](https://github.com/pruthvirajshinde2468-source/claude-stem-tutor-skill)**. This skill was part of STEM Tutor up to v2.1.3.

## Credits

3D: [three.js](https://threejs.org/). Driver and motor data: BTT TMC2208 V3.0 wiki, seller data for the NEMA 17.

## Contributing

New library parts, scenes and fixes are welcome. Open an issue or a pull request. ⭐ Star the repo if it helps you.

## License

[MIT](LICENSE)
