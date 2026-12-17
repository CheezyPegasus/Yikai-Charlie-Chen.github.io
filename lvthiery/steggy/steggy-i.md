# Project Steggy — Reengineering the Fender Stratocaster

*An intersection of engineering, craftsmanship, and musical expression.*

**Instrument:** Fender American Professional Stratocaster  
**Finish:** Ocean Turquoise  
**Location:** Carnegie Mellon University, Pittsburgh, PA  
**Core project completed:** November 6, 2026  
**Disciplines:** Mechanical Engineering, Electrical Engineering, Luthiery

<p class="steggy-acknowledgment" style="font-family: Georgia, 'Palatino Linotype', serif; font-style: italic; font-size: 1.2em; line-height: 1.65;">Thank you so much to my wonderful friend, linguist, frog-lover, and philosophy TA Kaila Hahn for generously gifting me this guitar to make more music and subsequently make this project possible.</p>

## 01 — Design Philosophy

Steggy is my dedicated indie rock, Midwest emo, and J-Rock guitar. The objective of this project was to preserve the traditional character of an American Fender Stratocaster while introducing modern ergonomics and expanded tonal versatility.

Aesthetically, the combination of Ocean Turquoise, a tortoiseshell pickguard, white single-coil pickups, and a rosewood fingerboard shares some similarities with Mateus Asato's Stratocaster. However, the instrument incorporates my own mechanical and electrical design decisions.

The project explores how engineering can complement artistic expression without compromising the original identity of an instrument.

## 02 — Mechanical Engineering

### Neck-Heel Sculpting

The traditional four-bolt Stratocaster neck heel can restrict comfortable access to the upper frets. To address this, I manually reshaped the heel to create a smoother, more ergonomic transition between the neck and body.

At CMU's TechSpark, I learned how to operate a woodworking rasp in under ten minutes and immediately applied the technique to the instrument.

The process involved controlled material removal, contour shaping, and progressive smoothing while preserving the structural integrity of the neck joint.

### Precision Measurement and Drilling

The mechanical phase also involved developing practical fabrication skills, including:

- Precision measurement using calipers.
- Tape marking for drilling references and depth control.
- Hardware positioning and alignment.
- Controlled drilling and mechanical reassembly.
- Evaluating component fit and clearance.

These techniques emphasized the importance of preparation and dimensional accuracy when performing irreversible modifications.

*[Insert photograph of the finished neck heel]*

## 03 — Electrical Engineering

### Passive Ten-Voice Switching Architecture

The original five-position Stratocaster switching system was replaced with a Free-Way 5B5-01 ten-position blade switch, retaining the instrument's original Fender V-Mod single-coil pickups.

Using the manufacturer's B004 Scheme B schematic as a foundation, I implemented and adapted a passive series/parallel switching architecture.

The resulting system provides expanded tonal possibilities while retaining the traditional appearance of the instrument.

Conceptually, the modification draws parallels with modern multi-voice pickup systems such as Fishman Fluence. However, rather than relying on active electronic voicing, Steggy achieves its tonal versatility through different electrical combinations of its existing passive pickups.

No battery or additional external switch is required.

### Custom Control Architecture — The Nothingnizer

The original three-knob control layout was reorganized into:

| Control | Function |
|---|---|
| Volume | 250kΩ master volume |
| Tone #1 | Nothingnizer — grounding junction |
| Tone #2 | 250kΩ master tone |

The middle potentiometer, humorously named the *Nothingnizer*, has two purposes:

1. Its conductive metal casing serves as a shared grounding junction within the electrical system.
2. Its physical presence allows for potential future functionality without requiring additional pickguard modifications.

All three electrical terminals of the Nothingnizer remain disconnected from the signal circuit. Ground jumpers connect the potentiometer casings to establish a common electrical ground.

This arrangement preserves the traditional Stratocaster control layout while avoiding unnecessary circuit complexity.

![Free-Way B004 schematic with Steggy Nothingnizer grounding annotation](assets/b004-steggy-annotated.png)

*Original switching schematic courtesy of Free-Way. Grounding-layout annotations represent my own implementation.*

### Circuit Implementation and Soldering

The electrical modification involved disassembling the original wiring harness, interpreting the manufacturer's schematic, reorganizing the potentiometers to accommodate component clearances, and soldering the new circuit.

The closely spaced terminals on the Free-Way switch presented a practical challenge, requiring careful wire preparation and solder placement.

The project provided hands-on experience in:

- Electrical schematic interpretation.
- Passive circuit adaptation.
- Series and parallel pickup configurations.
- Grounding architecture.
- PCB-pad soldering.
- Component placement and clearance management.
- Functional testing and troubleshooting.

## 04 — Implementation Timeline

### Session 1 — October 30, 2026

- Neck-heel sculpting.
- Mechanical fabrication and basic reassembly.
- Removal of the original electrical connections.
- Potentiometer repositioning to resolve capacitor clearance.

### Session 2 — November 5, 2026

- Free-Way ten-position switch wiring.
- Master volume and master tone implementation.
- Nothingnizer grounding integration.
- Completion of the pickguard wiring in approximately one focused hour.

### Session 3 — November 6, 2026

- Final electrical connections.
- Complete instrument reassembly.
- Master volume and tone testing.
- Switching and tonal-response testing.
- Successful functional completion.

## 05 — Final Result

Steggy retains the visual identity and single-coil character of a traditional Fender Stratocaster while introducing improved upper-fret ergonomics and expanded passive switching capabilities.

Although I generally prefer medium-jumbo frets, the original narrow-tall frets remain comfortable and functional. They have been intentionally preserved.

The instrument is now fully assembled, functional, and ready for relocation to the San Francisco Bay Area.

*[Insert completed instrument photograph]*

## 06 — Future Exploration

One potential future refinement is developing an offset-inspired tremolo response, drawing inspiration from the Fender Jazzmaster and Jaguar.

The objective would be to achieve gentle, expressive pitch modulation suitable for indie rock, Midwest emo, and J-Rock through adjustments to the existing Stratocaster tremolo system.

I recognize that the two mechanisms are fundamentally different and that a Stratocaster cannot fully reproduce the behind-the-bridge resonance or mechanical response of a traditional offset vibrato.

This remains an optional exploration rather than a requirement for project completion.

## 07 — Sound Demonstrations

*Audio and video demonstrations will be recorded and uploaded to YouTube at a later date.*

The demonstrations will showcase the instrument's expanded switching capabilities, clean articulation, chord voicings, and suitability for its designated musical genres.

*[Insert YouTube video embed]*

## 08 — Reflection

This project reinforced the relationship between technical knowledge, practical craftsmanship, and artistic intention.

Learning to use unfamiliar woodworking tools, developing precision drilling techniques, interpreting electrical schematics, and implementing a custom wiring architecture allowed me to approach instrument modification as a multidisciplinary engineering problem.

It also demonstrated the importance of working with sufficient preparation and mental focus. Tasks that initially appeared overwhelming became manageable when approached systematically with the appropriate resources.

Ultimately, Steggy represents my interest in bridging the engineering and artistic communities at Carnegie Mellon University.

It is not simply a modified guitar, but a functional musical instrument shaped by my own technical decisions, musical preferences, and craftsmanship.

---

**Project status:** Functionally complete  
**Future work:** Optional cosmetic refinements, tremolo experimentation, and sound demonstrations.
