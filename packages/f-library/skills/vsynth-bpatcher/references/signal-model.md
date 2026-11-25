# Vsynth as a signal system: control, triggers, time, audio

Part of the vsynth-bpatcher skill. Read this before designing a module that produces or conditions a control value (an LFO, envelope, clock, trigger, follower, analysis scalar) or that sits next to audio. It records how Vsynth moves non-image signals, found by reading the installed package's patchers (offline, not run in Max, 2026-11-24). The f_ repo's `docs/vsynth-reference/` has the per-module detail; this file is the working summary.

## Read the installed package, not a project copy

The ground truth is `~/Documents/Max 9/Packages/Vsynth/patchers/` (and `code/`, `help/`, `javascript/`). Project folders next to it hold per-project snapshots of some `vs_*.maxpat`; they are incomplete (`vs_sync_time`, `vs_audio2video` and `vs_s&h` were missing from every snapshot checked) and may be old. A `.maxpat` is JSON: dump each box's `text`, comments and codebox `code`, recursing into `patcher` for subpatchers, and list `patchline` source and destination to see what feeds what. A name or a doc label is not evidence (`vs_filter_temp` was labeled attack/release and has one coefficient; `vs_envelope` was assumed a follower and is a one-shot generator).

## A control signal is a texture

A modulation source writes a `float32` texture (1x1 for a scalar, full frame for a field) and any module with a texture inlet reads it with `sample(in, norm)`. `vs_lfo`, `vs_envelope` and the WFGs do this. Consequences:

- The texture modules already process control signals when given a 1x1 texture: `vs_vca` (`in1 * (bias + am * in2)`, a ducker with an inverted modulator), `vs_op2` (mix, min, max), `vs_comparator`, `vs_frame_delay` (control delay), `vs_filter_temp` (symmetric slew), `vs_s&h`, `vs_wavefolder`, `vs_transfer_curves`. Check them before building a scalar module.
- A full-frame control texture is a field of independent control voices, and a 1xN texture is a list.
- A pix cannot keep CPU state or fire events. Hysteresis logic, clocks, probability and per-element holds belong in `js` or Max objects (the `f_lfo` and `f_util_vary` pattern).
- Use `@type float32` for control values; `char` quantizes.

An f_ control module sends the value twice, texture outlet first and float outlet second, so it can stand in for `vs_lfo` (as `f_lfo` does).

## Triggers

`vs_s&h` and `vs_envelope` list `bang` in their `routepass`, so a `bang` message is accepted, and both embed the `vs_b2b` idiom (mean luma by `jit.3m`, `> 0.5`, `onebang`) as an optional brightness trigger. `trig_res` is a global reset that `vs_newTime` listens for. No clock, divider or trigger generator exists in Vsynth; `vs_sync_time` is a ratio selector over global time (`timediv.txt`), not a tempo.

## Time is counted in frames

`vs_envelope` times are multiplied by 60 (frames at an assumed 60 fps), `vs_bline` interpolates over 6 frames, `vs_filter_temp` uses a per-frame coefficient. A module that counts frames stretches when the render rate drops. For feel that survives a rate change, compute from elapsed time: `f_lfo` adds `dt * freq` per tick and clamps `dt` to 250 ms so a stall does not jump. Pick one convention per module and say which in its doc. `f_vf_stamp` counts frames in its patcher on purpose ("counters, never timers"), since a held press needs to be seen by whole rendered frames.

## DSP: who turns it on

`vs_render` runs on a `qmetro` and contains no `dac~`, `startwindow` or DSP message, so a video-only patch has DSP off. A module that needs DSP must start it or say it needs it: `vs_envelope_follower` and `vs_audio2video` each wire `loadbang` to a `[1]` message into `dac~`. A control module meant for video-only patches must not depend on DSP; use message-rate `js` driven by `r draw`.

The audio-to-control boundary in Vsynth (`vs_envelope_follower`): `peakamp~` is banged by `r draw`, the level goes into a 1x1 matrix, and `jit.slide` smooths it with separate `slide_up` and `slide_down` (factors in ticks, not ms; it takes a matrix of any size, so a 1xN list gets independent followers). After the sampling point everything is message rate.

## The vector subsystem: Vsynth's audio-rate half

`patchers/vector/` (32 patchers) is a separate module family whose cable is an audio-rate XY (and optional B, brightness) `mc` signal for an oscilloscope in XY mode or a vector display; modules use `gen~`, `mcs.gen~` and `mc.*`. DSP is the medium (the launcher recommends a 192 kHz interface). Bridges: `vector_tex2audio` and the texture-taking generators (raster, grid, poly raster, outline) turn textures into XY signals; `vector_audio2tex` turns XY-B into a texture through a `jit.gl.mesh @draw_mode line_strip` captured by a `jit.gl.node`. Output goes through one `vector_3ch_out` (channels and brightness delay saved in `vector_io_config.json`) or the Sosci VST (`vector_sosci`). Its parameters are smoothed by a `p bline` (`r draw`, `pak f 6`, `bline`). f_ modules are all raster, so a vector request is a different signal type: ask whether it needs DSP and a 192 kHz interface before designing it, and use the bridges above to meet a texture. Detail: the f_ repo's `docs/vsynth-reference/module-inventory.md`, "Vector Subsystem".

## Readback

Vsynth's idiom for "a texture value as a number" is `jit.gl.asyncread` into `jit.3m` (mean, min, max). It is one frame late (interleaved mode) and costs a readback; `f_util_profile` uses the same path to build its 128x1 and 1x128 textures with `jit.dimop` and `js`. Check the Max Global Context preference first if `asyncread` outputs nothing (`docs/max-reference/jit_gl_asyncread_architecture.md`).

## Per-pixel state

State in a pix is a float32 RGBA feedback loop (two `jit.gl.pix`, draw order = one frame of delay; see `docs/max-reference/temporal_synthesis_architecture.md`). Several values can share the four channels (`f_wave_field` packs `u` and `v`; `f_tf_smooth` keeps three tensor components). `vs_filter_temp`'s `attack` is one coefficient, so asymmetric rise and fall, hold counters and hysteresis per pixel have to be built, and `dt` has to be fed in as a Param each draw for ms times.

## When to apply

- Designing an LFO, envelope, clock, trigger, follower, quantizer or analysis scalar: read this, then the inventory's "Control signals in Vsynth" table.
- A request for an "audio-style" module on video: first ask whether a texture module above already does it on a 1x1 texture.
- Anything that needs DSP: decide and document who starts it.
