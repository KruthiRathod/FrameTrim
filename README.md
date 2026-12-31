# FrameTrim v0.1.0

A local functional CLI for **strict, verified decoded frame range trimming**, distinct from FrameProof (comparison) and FrameSafe (transfer). No visual editing, transcoding presets, AI generation, arbitrary packet-copy shortcut, GUI, branding, installer, network or paid service. The original is never modified.

## Use

Python 3.10+. Install FFmpeg and FFprobe (FFmpeg 5.1+ with `libx264`, PCM and rawvideo support; local verification used 7.1.6). Add both executables to PATH. Source directory can be extracted anywhere. No third-party Python packages.

```sh
python -m frametrim --version
python -m frametrim inspect "D:/Footage/C0145.mov"
python -m frametrim trim "D:/Footage/C0145.mov" "C:/Exports/C0145_cut.mov" --in 100 --out 150
```

IN/OUT are **zero-based decoded presentation frame indices, IN inclusive, OUT exclusive**. That example requests original frames 100–149 (50 total). This is not timecode, packet index, frame number inferred from filename, seconds or a guessed source range. Supply the editorial boundaries yourself. Output is a new `.mov` file, rebased to zero, with exact decoded count and cadence/audio sample boundaries. The destination parent must already exist and support same-filesystem hard links (e.g. ordinary NTFS/ext4/APFS local directories); unsupported destinations are refused rather than risking partial output or overwrite.

`inspect` reads all frame/audio timing metadata and reports the verified supportable stream structure without writing. `trim` prints a JSON verification receipt; CLI exit code 0 means all acceptance checks passed and the verified output was published. Exit 2 means refused or failure; 130 interrupted. A successful receipt records input/output frame counts, rational fps/period/duration, raster, exact audio sample IN/OUT and output count per channel, decoded frame hash sequence and PCM hash, source before/after SHA-256, output file SHA-256, and how the cut was produced. Capture stdout into a separate new file if desired (your shell controls any redirection; do not redirect onto the original).

## Narrow supported scope

The release explicitly **does not claim all footage is supported**:

- Source actual MOV/MP4/M4V, Matroska (MKV) or AVI matching its extension, FFmpeg-decodable. Exactly one progressive, square-pixel, fixed even raster 8-bit `yuv420p` video stream. No additional video, subtitle, data/timecode, attached art, embedded closed-caption stream metadata, display transform, non-square raster or HDR-encoded transfer. At least two decoded source frames to establish cadence.
- Strict constant frame rate: exact explicit decoded PTS agree with best-effort PTS, every presentation timestamp increases by a single rational frame period, every decoded frame has one exact duration interval, and declared average and nominal rates agree. Declared stream duration/start checked if present. Variable rate, missing/estimated/duplicate timestamp, uncertain duration, interlace, dynamic raster/pixel format and corrupt decode are refused.
- No audio, or exactly one original native uncompressed signed 16-bit little-endian PCM (`pcm_s16le`) track with explicitly declared mono or stereo channel layout. Original audio and video begin at the exact same rational instant; decoded PCM frames have continuous exact sample PTS with no priming. Audio intervals are derived from the selected video frame boundaries and original sample rate **only when both are exactly integer samples** and audio covers the selection. No rounding, padding, resampling, delay guesses or AAC/MP3/compressed audio. At 30000/1001fps and 48kHz, IN and OUT must be multiples of five decoded frames; other rates may have different integer boundaries. The source itself is retained if unsupported.
- Output is MOV. A whole, zero-origin, exactly aligned MOV whose entire PCM stream is included can be copied **byte-for-byte, without re-encoding**. Other accepted ranges use the strictly verified lossless H.264 (`libx264 -crf 0`) video and uncompressed PCM re-encode. Arbitrary compressed-stream copy near keyframes can retain wrong frames or audio packets; this release intentionally refuses to claim it is exact. Lossless video refers to verified decoded pixel values, not identical encoded H.264 packets. Original known color tags are checked. Partial trims strip general metadata and chapters; not an archival metadata-preservation tool. No subtitles/timecode tracks carried forward. Source container and original remain untouched.
- Explicit output fps is the verified source rational rate, not a guessed or changed display cadence. No output frame is accepted unless count, PTS intervals and decoded pixel SHA-256 sequence match every requested source frame. PCM is verified by decoded byte SHA-256 and independent exact sample count/continuity. Any FFmpeg error or mismatch blocks publication.

## Safety and performance

FrameTrim reads source media and writes a temporary candidate in the selected output directory. It decodes and validates the entire source stream timing, computes the requested source decoded frame hashes and PCM hash, stages, then decodes/verifies the output. A cryptographic SHA-256 of the source before and after must match and ordinary stat identity/size/timestamps must remain unchanged. The final new name is published using a no-overwrite hard link only after candidate verification, avoiding partial final files and clobbering. Existing output paths, symlinks/hardlink names and an output equal to the source are refused. Temporary candidates made by this run are cleaned up. Normal file reads can update OS access time. Not a defense against malicious concurrent filesystem replacement; choose trusted local media and destination. FFmpeg/FFprobe use a container allowlist and disable network protocols, but are not a decoder sandbox. Use maintained binaries and trusted sources.

Expect multiple full or partial decode passes, complete source-byte hashing twice, and decoded timestamp/hash lists in memory; large source clips may be slow or memory-intensive. There are no background uploads. The source video-hash sequence is SHA-256 of the ordered per-frame SHA-256 strings (each frame verified individually); the PCM hash is of the exact contiguous decoded interleaved sample bytes, not an encoded packet count. This is a strict technical verifier, not a guarantee of player/editor compatibility, visual quality or arbitrary codec support. If an abrupt process interruption occurs after final linking, an already verified output may exist even without the success receipt; do not overwrite it.

## Tests

```sh
python -m unittest discover -s tests -v
```

Unit tests do not require FFmpeg. Integration cases generate synthetic test-pattern video and deterministic changing PCM sample values locally. They verify actual CLI partial/one-frame/full-file results, byte-for-byte decoded raw frame and audio slice equality (independent of internal hash report), exact sample boundaries at fractional fps, fractional no-audio cut, refusal of invalid range/unsupported AAC/VFR/unaligned samples, source preservation, and no-overwrite publication. FFmpeg-dependent tests skip if FFmpeg/FFprobe/libx264 are unavailable. Windows/Ubuntu Python 3.10/3.12 CI workflow is included; hosted CI and platform/hardware validation are not claimed from local tests.

Copyright © 2027 Kruthik Rathod. No open-source licence has been granted in this source package. Public visibility alone does not grant redistribution rights.
