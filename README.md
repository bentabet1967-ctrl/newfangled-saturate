<div align="center">

# 🎚️ Newfangled Saturate — Harmonic Color & Drive Sculpting for Windows

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://bentabet1967-ctrl.github.io/newfangled-saturate/)

[![ps-core](https://img.shields.io/badge/PS--CORE-5%2B-06b6d4?style=social&labelColor=0d1117)]() [![status](https://img.shields.io/badge/STATUS-PRODUCTION-2ea44f?style=social&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WINDOWS_11-22d3ee?style=social&labelColor=0d1117)]()

</div>

---

Newfangled Saturate is a harmonic color processor for Windows 10/11 that shapes and sculpts saturation, drive, and mix behavior across channels, letting you dial in harmonic richness and gentle compression on full mixes and individual tracks. It pairs a compact control surface with per-channel and per-band drive sculpting, four saturation engines, and a dry/wet blend that keeps parallel-style color within easy reach. Open presets and A/B snapshots make it simple to audition tonal moves against the dry signal, while auto gain compensation keeps comparisons honest as drive climbs. The sections below map the workflow from first launch through preset handling, engine selection, keyboard shortcuts, offline rendering, and diagnostics, so you can move from setup to finished color fast.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Per-channel drive sculpting** — adjust saturation amount independently across linked and unlinked channel groups, so a drum bus can lean hard into color while the master stays restrained.
- **Four saturation engines** — Clean, Tape, Tube, and Console profiles, each with its own harmonic fingerprint, selectable per instance.
- **Dry/wet mix control** — blend the saturated signal against the untouched input for parallel-style treatment without extra routing.
- **Auto gain compensation** — output level normalizes as drive climbs, keeping A/B comparisons honest and your ears fresh.
- **Per-band harmonic tilt** — bias drive toward low, mid, or high content before saturation, steering color exactly where the mix needs it.
- **Gentle compression stage** — soft-knee level control follows saturation, gluing peaks without smothering transients.
- **Preset A/B snapshot slots** — store and recall two full plugin states for instant side-by-side listening.
- **Offline render helper** — print saturation to WAV outside the DAW via `nsrender.exe`, using the same engine code as the plugin.
- **Visual gain-staging feedback** — drive, mix, and trim readouts update live, so gain changes stay visible while you sculpt.

## How it works

Saturate works by running your signal through a short, deliberate chain: harmonic drive first, then tonal shaping, then a gentle compression stage, then a dry/wet blend that lets the processed color sit beside the untouched input. Nothing is hidden behind menus — every stage is exposed on the main panel so you can see how the sound is being built as you turn a knob.

**The signal path, left to right.** Your input arrives and passes through the harmonic drive stage, where the selected engine decides the character of the added color. From there the per-band harmonic tilt biases how much drive lands on lows, mids, or highs before the saturation itself — think of it as aiming the color rather than flooding the whole spectrum. The compression stage then smooths peaks with a soft knee, so the harmonics you just added stay musical instead of spiky. Finally, the mix control folds the processed signal back against the dry original, giving you parallel-style blending without extra routing.

**Engines as lenses.** Each of the four engines — Clean, Tape, Tube, and Console — is a different harmonic profile rather than a different effect. Switching engines changes the ratio of even to odd harmonics, the shape of the knee, and the amount of latency the stage introduces. The Clean engine leans odd-order and near-transparent; Console leans odd-heavy with a faster attack for individual tracks and stems. You can audition engines against a fixed drive and mix setting to hear the profile shift without chasing the gain.

**Gain staging that stays honest.** Auto gain compensation normalizes output as drive increases, so A/B comparisons reflect tone rather than loudness. With it on, pushing drive reveals character; with it off, you hear the level the saturation actually adds. Output trim is there for the final manual adjustment.

**Channel behavior.** Channel groups are linked by default, but mix link can be released so each group carries its own drive and mix amounts. Per-channel drive sculpting means a drum bus and a vocal chain can share one instance's engine and preset while still moving independently.

**Two states, one keystroke.** A/B snapshot slots store full plugin states so you can flip between two complete settings mid-listen, copy A to B, and keep working from whichever version earns its place. Presets capture the whole surface, so an A/B comparison survives a session reload.

**Outside the host.** The offline render helper runs the same engine code as the plugin against WAV input, writing the result to a file you name. Because it shares the engine implementation, an offline render matches what you hear in-host at the same settings — useful for batch work, stem printing, and checking a chain without opening a session.

## Workflow

Start by placing Saturate on the source: open an instance on a full mix, a bus, or a single track, then choose the engine that matches the character you hear in your head — Clean for a whisper of odd-order sparkle, Tape for glue on a drum bus, Tube for vocal warmth, Console for assertive stem energy. Set drive first and let auto gain compensation hold the output steady so your ears judge color, not loudness.

Shape the tone before the harmonics land. Use per-band harmonic tilt to lean drive toward the lows for weight, the mids for presence, or the highs for air, then fine-tune with the mix control to sit the saturated signal beside the dry input — parallel color without a second bus. When channel groups are linked, one gesture moves the whole image; unlink them to sculpt each side independently.

Audition against yourself, not your memory. Drop a snapshot into slot A, twist drive and tilt into slot B, and flip between them with a keystroke while the mix plays. Copy A to B when you want to branch from a known-good state rather than start over. The gentle compression stage follows saturation, so watch the gain reduction as you push drive — a little movement is the point.

When a sound is finished, render it outside the host for consistency: point the offline helper at your WAV, pick the same engine and preset, and write the result to disk. Factory banks give you a starting palette; your own presets and snapshots live in your user folder and travel with you across updates.

A steady loop: pick the engine, dial drive until the color blooms, tilt the harmonics into place, blend with mix, then A/B until the choice is obvious.

## FAQ

### Does the saturation hit every channel the same way out of the box?

Not quite. Channels start linked, so a single drive setting paints the whole canvas evenly at first. The moment you want brushwork per stroke, toggle mix link off and each group picks up its own drive and blend values. Loading a preset restores the linking state saved with it, so your per-channel sculpture returns intact.

### Can I shape a render without a session open?

Yes. The offline render helper works like a sketchpad outside the canvas: feed it a WAV, choose an engine and preset, and it bakes the same harmonic color the plugin produces in-host. The engine code is shared, so what you hear in the mix is what lands in the file.

### Do the A/B snapshots stick around between versions?

They do. Snapshots live in the user preset folder as `.nsp` files, and the installer leaves that folder alone, so your two-state comparisons survive updates. Before a big host migration, copy that folder somewhere safe, the way you'd keep a spare print of a favorite painting.

### Which engine should I reach for first when sketching a mix?

Start with Tape if you want glue across a full mix, and switch to Tube when a vocal or bass needs asymmetric weight. Console leans brighter and faster, better suited to individual tracks and stems than to a whole bus. The Clean engine strips the color down to odd-order shimmer, handy when you want texture without shifting the tonal center.

### How do I keep levels honest while pushing drive?

Leave auto gain compensation on. It trims the output as drive climbs, so your A/B toggle compares character rather than loudness. Nudge drive with the arrow keys and watch the mix blend in real time; the trim follows so the picture stays balanced instead of just brighter.

### What's the quickest way to compare two saturation settings?

Save your first pass into snapshot A, copy it to B, then reshape B and flip between them with the A/B toggle. Both states keep their engine, drive, mix, and gain-comp settings, so the comparison is a true side-by-side rather than a memory test.

### Why does the first launch feel different from later ones?

The plugin builds its settings file and rolling logs on that first run, which is why startup can pause briefly. After that, engine defaults and UI scale load from the settings file, and the advanced panel remembers whether you left it open.

### Can I take the saturation further without touching the main controls?

Yes. The advanced panel exposes per-band harmonic tilt and the post-saturation compression stage, letting you bias drive toward lows, mids, or highs before the engine colors the signal. Think of it as adjusting the lighting before the photo, not retouching afterward.

## License

Newfangled Saturate ships under the MIT License, and the full text lives in the LICENSE file at the root of the project. Think of it as the patchbay for your workflow: it grants permission to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided the copyright notice and permission notice travel with every copy or substantial portion of the code.

In practical, hands-on terms, this means you can wire Saturate into your own projects, adapt its saturation and drive logic for your own tools, and pass it along to collaborators, all without asking first. The one condition is attribution: keep the notice intact so the lineage of the work stays visible, the way a chain of well-labeled stems keeps a session legible to whoever opens it next.

The software is provided as-is, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

For teams that want the full legal detail, the LICENSE file is the authoritative reference and should be read before redistribution or incorporation into a larger product.