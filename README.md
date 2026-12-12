# S700rx

A browser editor for the Akai S700 and X7000 samplers. It holds a set of sounds in slots, edits them, builds programs on a keyboard view, and can send them to the sampler, read them back, or record through the sampler over MIDI. It also reads Quick Disk images from an S700 or an S612 (as saved by a Gotek or HxC, or the old library files) so earlier sounds can be brought in.

**Status: first release (now v0.3), tested on a real Akai S700 with the ASK70 board.** Connecting, reading and sending sounds and settings (including a 9,775-word sample and several slots), programs and key ranges, live edit, the pitch ceiling, Poly/Mono and the MIDI modes (including Multi program) have all been tried on hardware. **Not yet tried on hardware:** disk images written by the app (the disk reader is checked against real disk images), recording through the sampler, and audio-trigger notes. Please report what you find.

## Quick start

1. Open the page in **Chrome or Edge**, which have Web MIDI (needed for a real sampler). It also works as an installed app (use the install button in the address bar) and then opens offline.
2. Drop WAV or AIFF files (or `.qd` disk images from an S700 or an S612) onto the page, or use **Import sounds**. Each fills the next free slot.
3. Press **Demo unit** to try sending and reading with a simulated sampler, or **Connect** and choose the MIDI ports for a real one.

## What it does

- **Slots.** Six slots (sixteen with the ASK70 option, tick it under Setup). One sound per slot, as on the sampler.
- **Sample.** Name, waveform with draggable Start, Loop and End, mode (one shot, looping, alternating, drum), rate, reversed, and the sampler's own settings as knobs: filter, release, level, LFO, fine tune and velocity amounts. The sampler's limit is shown: a sample holds at most 32,752 words, so the time depends on the rate (about 0.83 s at the top rate, over 8 s at the lowest).
- **Waveform tools.** Drag a marker to move it, drag anywhere else to select, scroll the wheel to zoom (Shift+wheel moves along, or drag the strip under the wave). Trim, Cut, Crop, Silence, Louder and Quieter, Normalise, Invert, and fades shaped with the round knobs below the wave (linear, fast or slow curve). The tools act on the selection, or on the whole sound when nothing is selected. Undo (also Ctrl+Z) and Space to play.
- **Disk images (`.qd`).** Drop one onto the page. An S700 or X7000 disk comes in with its sound, settings and programs. An **S612 disk** (the S700 can load these too) is read as well: its sound, Start and End, loop and mode come across, and it is put in program 1 across the keyboard. **An S612 disk holds no sample rate**, so the slot starts at about 31 kHz: choose the Rate it was sampled at (this changes pitch and length, not the words). The S612's other settings (LFO, filter and so on) are not used. Export disk (.qd) writes S700 disks.
- **Programs.** One program in view at a time on a keyboard you can click to hear (optionally on the sampler too), with a coloured strip for each sample's key range. Drag a zone to move it or its ends to resize it, set transpose and constant pitch, and set the audio trigger note. Drag a sample onto a key, or onto another program's button to put it there. A program is every sample with a key range in it. **Programs live in each sample's settings, so after you change a program (add, move or resize a zone, or build a kit) send the samples again** (Send all, Send slot, or tick Live edit) or the sampler keeps the old ranges.
- **Single cycle waves.** A generator that makes a one-cycle waveform, set to loop, in the next free slot. Pick a **Single cycle** shape: sine, triangle, saw, square, pulse, harmonics or an AKWF wave. Then shape it. **Pulse width** appears for pulse. **Morph to** blends the shape into another by a percentage. **Fold** wave-folds it and **Clip** clips it, both adding harmonics. For **Harmonics**, drag across the bar graph to set the level of harmonics 1 to 32 (or pick a preset), and use **Phase twist** to shift their phases. **Reset** returns the sliders to their starting values. The small picture shows the cycle that **Make** will create, and the dice button picks a random setting. **Words** is how many words one cycle has and **Rate** is the sample rate; the pitch at the root key is the rate divided by the words, so fewer words at a high rate play higher. **Preview** loops the cycle through your computer's speakers (not the sampler), following the controls, on the note you choose, before anything is made. The **AKWF waves** browser loads single-cycle waves from the Adventure Kid Waveforms collection (CC0); they are fetched from GitHub when you open a folder, so it needs the internet. Click a wave and press Make; the same Words, Rate, Morph, Fold and Clip controls apply. The sampler repeats the pitch an octave down above a sample's fold key (the page shows "right pitch up to about" for each sound), so a short cycle at a high rate reaches higher notes before it folds.
- **Program maker.** Drum kit (one key each), pitched zone, or automatic mapping by pitch or in even steps.
- **Projects.** Save every slot, its sound, settings and key ranges as one `.s700rx` file and open it later.
- **ON SAMPLER / ON COMPUTER.** Every slot says where its sound lives: ON SAMPLER when this computer's copy (sound and settings) matches what was last sent to, or read from, the sampler in this session; ON COMPUTER otherwise, including after any edit. It is a record of the last exchange, not a live check, so a change made on the sampler's own front panel is not noticed.
- **Sampler (MIDI).** Send a slot, read a slot, send or read all, using the sample dump and the sampler's parameter messages. Read what you recorded on the unit, edit it here, send it back, or export it as WAV. An optional Live edit sends changes to settings, key ranges and markers as you make them.
- **Record.** A small panel on the left: pick a slot to play, set a count-in, and play its sound into the sampler's input. The panel shows the bandwidth setting to use on the S700. Arm the unit yourself during the count-in (MIDI is not assumed to be able to). Then read the slot back, which checks the level, trigger timing and how closely it follows what was played. It reads into the first empty slot by default so nothing is overwritten.
- **Export.** Save a slot's sound as a WAV, or every slot at once as a zip of WAVs. Looping sounds carry their loop points and root note.

## MIDI interface

Reading sounds works on any MIDI interface. **Sending a long sound needs an interface that passes a long System Exclusive message unbroken.** A sampler needs the whole sound in one message, and some USB-to-MIDI paths drop data after about 1 KB (one sequencer's USB-to-MIDI path did, a Midihub did not). The page checks that the sampler acknowledged every block, and says so if it did not. If your interface loses long messages, short sounds (about 8 blocks, roughly 330 words) still send, or write a disk image for a Gotek instead.

## MIDI mode and Multi program

Under Setup and the Sampler panel you can set the sampler's MIDI mode from the page (all nine modes in the manual), choose which channel the page plays notes on, and make the sampler ignore Program Change. In **Multi program** mode each MIDI channel plays its own program (channel 1 plays P1, channel 2 plays P2, and so on); the sampler must be on P1 for this to work, and the page selects P1 for you. The page names notes with middle C as C3 (Akai) unless you change it under Setup. Changing the mode writes the sampler's global settings, so check your own settings first. The Poly/Mono switch sends the standard MIDI messages.

## Notes

- The S700 reads one sample per disk side. S700rx works with slots and projects instead, and does not aim to replace the sampler's disk handling. Writing a disk image from a slot is possible but untested on a real unit. Reading disks has been tried on an S612 disk from a Gotek, which the app reads (the same disk loaded on the S700 and read over MIDI is the reference).
- Sending a sound takes time over MIDI: about 13 seconds for 20,000 words.
- Nothing is stored between visits. Use **Save project** before closing the tab.
- Recording needs the sampler armed by hand during the count-in.

## Credits and licence

Built by OPT. Released under the GNU General Public License v3 (see `LICENSE`).

The MIDI message layout was worked out with the help of the description in the MIT-licensed Axs7 project by rogerkl; the code here is written from scratch. The sample transfer handshake and the global settings message were checked against the source of Harald Plontke's X7000 program for the Atari ST (his site allows free use of that source and asks for a copyright notice: © Harald Plontke). No code was copied. The AKWF browser loads single-cycle waveforms from the Adventure Kid Waveforms collection (AKWF-FREE, CC0, by Kristoffer Ekstrand / Adventure Kid); none are bundled, they are fetched on demand. Akai, S700 and X7000 are trademarks of their owners; this project is not affiliated with them.
