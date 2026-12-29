# Development updates

These notes describe progress in internal alpha builds, not public releases.

## 29 December 2026

[Editing the trailer and opening Alpha applications](DEVLOG_2026-12-29.md)

- Tested an edit with real screen recordings and a 1440p60 export.
- Fixed a rounding error that could prevent placing the last frame of a video.
- Added a frame counter, direct title editing, cinematic text animation, source trim handles and simpler controls in the development candidate. Focused tests passed; the next native build and full validation are still pending.
- Published the new official website and opened [Alpha applications](https://cutboldstudio.pages.dev/#join-alpha). The editor is not available for public download yet.

## 27 December 2026

[Read the 27 December update](DEVLOG_2026-12-27.md).

- Improved reverse playback: 60.00 fps with HD input and 59.83 fps with 4K input, measured on a 640 × 360 desktop preview on the development PC.
- Validated Source Monitor, Freeze/Flip, Reverse, range export, linked editing, audio mixer and the local Brand Kit foundation in an internal Windows build.
- Tested scrolling through 500 media posters and cancelling a pending poster when its material is removed.
- Passed 942 automated tests. Automatic quality, proxy preparation, transition smoothness and wider hardware checks remain in progress.

## 26 December 2026

[Read the development update](DEVLOG_2026-12-26.md).

- Validated a new internal Windows build with actual editing, project recovery, animations, effects, audio, subtitles and Full HD MP4 export.
- Improved recovery guards, export overwrite protection, linked editing, playback and keyframe continuity.
- Started real Polish and English offline speech recognition comparisons, including a custom vocabulary and word timing. Caption quality work is still in progress.
- Continued the modular workspace redesign and strengthened protection of original source media and project saves. Further editing tools and independent QA are in progress.

## 25 December 2026

[Read the development update](DEVLOG_2026-12-25.md).

- Improved drag-and-drop, automatic video layers, direct preview controls, transition resizing and playback restart.
- Added rounded corners for overlays and streamlined frequently used editor settings.
- Improved local project recovery, media-tool discovery and safety checks.
- Latest internal Windows smoke test: 18/18 checks passed on the development PC.
- Tested a separate, motion-based Smart Reframe prototype; editor integration is not yet available.

Preparing the installer and wider hardware validation before closed testing. No public download is available yet.

## 24 December 2026

[See the illustrated development update](DEVLOG_2026-12-24.md).

- Refined the editor's layout, inspector and playback controls, with a new graphite-blue appearance.
- Improved playback of image-based projects and fixed transparency when compositing PNG graphics.
- Improved memory use when previewing 4K projects using smaller preview copies. Export continues to use the original media.
- Added safeguards against accidentally overwriting files during batch export.
- Verified local Full HD export with stereo sound and tested 4K export using upscaled footage.

I'm still working on consistent playback, longer projects and testing on more Windows computers. The alpha is not available for download yet.
