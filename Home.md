# TRACE ATLAS
_A Meridia Telemetry Group product_

## Locating the resources you need now
Trace Atlas is a tablet that allows users to monitor and control Meridia Telemetry Probes as they search for extractable resources. Using Meridia Power Group Perpetualish Battery Packs, they can search indefinitely for the resources you need.

***
As the probes move and work, they play single melodies from curated lists of notes. As they work, the probes battery drains, and eventually the probe will shut down and recharge. During this time it stops playing its melody, and sometimes makes changes to it. Once the battery recharges, the probe turns back on and returns to work, playing its song as it does.

## Fleet Params - your key to mesh location success!
Fleets of probes connect to our networks with Meridia Comms Group Undersea Mesh Networks. Probes can globally send the data you need in the package you want.

***
The Fleet Params screen contains controls that effect the general sound of all robots.

### Transport & Composition
* Tempo: how fast the music plays. 
* Automatic Effects: Different effects will come and go as the music plays, this slider controls how intense the effects can get. Set it to zero to turn the automatic effects off.

### EQ & Filters & LFOs (& LFO drift)
* EQ: Three sliders to boost or reduce different bands (low, mid, and high) of frequencies.
* Low Pass Filter: acts like a thick wall or blanket for sound, cutting out harsh high pitches while letting deep, low frequencies pass through smoothly.
* High Pass Filter: acts like a tinny little smartphone speaker, shaving off the deep, thumping bass while letting bright, high frequencies pass through crisp and clear.
* LFO (Low Frequency Oscillator): an invisible, automatic hand turning a knob back and forth, where rate controls how fast it turns and depth controls how far it turns it.
* LFO Drift: A stacked LFO uses a secondary control wave to gently nudge the main LFO around, where setting rate drift or depth drift to a positive percentage causes the main speed or dial distance to wander higher, while a negative percentage pulls that baseline lower. A hand turning the hand that's turning the knob.

Note that each slider for the EQ, Low Pass Filter, and High Pass Filter has an associated LFO - the display beneath the sliders updates when you click on a slider. The drift section (the bottom two sliders), however, impacts all of the LFOs per section; meaning the drift settings for the mid EQ LFO are the same for the high EQ LFO, but they are not the same for the Low or High Pass Filter LFOs. 

### Time & Space
* Delay: acts like a clear audio echo, where time sets the delay between each repeated bounce, feedback controls how many times the echo repeats before fading out, and mix blends the wet, echoing signal with your original dry sound.
* Reverb: simulates the natural acoustics of a physical space, where decay controls how long the sound echoes and lingers in the room, pre-delay sets the brief moment of silence before those room reflections start, and mix blends the lush, ringing space with your original dry sound.

### Output
* Compression: automatically tames the volume of your sound when it gets too loud, using Threshold to set the volume level where the squishing starts, Ratio to control how aggressively that volume is turned down, Attack for how quickly the compressor reacts, and Release for how fast it lets go.

Knee smooths out the transition so the volume reduction kicks in either abruptly (hard knee) or gradually (soft knee), while Decay Mode dictates how the release behaves: Natural Decay lets the sound fade out smoothly according to physical room dynamics, whereas Controlled Decay actively clamps down on trailing audio tails to keep the signal tight and uniform. **Switching between decay modes with lots of reverb or delay on can cause massive distortion.**

* Limiter: acts as a strict brick wall for volume, capping your audio at a maximum ceiling so it can never exceed that level or distort, regardless of how loud the incoming signal gets.

## Probes - something something something
Here you can select a single probe, which brings you to the probe detail screen, where you can edit a lot of stuff related to how it sounds. Or, you can select All or a company from the filter on the left, which then allows you to use the options in the accordions beneath to mass edit probes at once. **Making every single probe sound identical can cause distortion.**

### Volume
Here you can solo, mute, or highlight (here it louder than the rest of the probes) your probe, and control its volume. The LFO on the volume acts like a chorus effect, making it shimmer a bit.

### Melody
#### Phrasing
Density is how many notes are played in a phrase. Motif Length is how many quarter notes long a phrase is. Shorter means more phrases can be repeated in a measure. While the rhythym played in the repeating phrase is always the same, Pitch Repeat controls whether it plays the same notes each time in the phrase. 
#### Frequency
Octaves determine how low or how high the probe can play. Note Variance - there's a list of notes that the probes can play from, and note variance says "only choose this many from that list" so you can set it to one and hear the same note played over and over in the measure.

### Envelope
An ADSR envelope shapes how a sound's volume or character changes over time from the moment a note is triggered to when it fades away:
* Attack: How fast the sound rises to its peak volume after you trigger a note.
* Decay: How quickly the sound drops from that peak down to its holding level.
* Sustain: The steady volume level the sound holds for as long as the note remains held down.
* Release: How long the sound takes to fade to complete silence after the note is released.

### Source
An oscillator is the core engine that generates the raw sound wave, allowing you to layer up to three stacked oscillators to build rich, complex tones.
* Type: The fundamental shape of the sound wave, choosing between smooth and gentle (Sine, Triangle), bright and buzzing (Sawtooth), hollow or woody (Square), or sharp and rhythmic (Phase Pulse).
* Gain: The individual volume level for that specific oscillator within the stack.
* Detune: A subtle pitch shift up or down that creates a thicker, swirling chorus effect when stacked against the other oscillators.
* Phase: Adjusts where in its cycle the wave starts playing, which can alter how the stacked waves combine and reinforce or cancel each other out.
* Interval (Phase Pulse only): Sets the timing distance or rhythmic spacing between pulse triggers when the Phase Pulse waveform is selected.