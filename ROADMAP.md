# Roadmap

CutBold Studio is a Rust-powered, offline-first video editor for Windows. These are development priorities, not release dates or promises that every feature is already available.

## Alpha applications — check live availability
- [Check current status and apply for Windows Alpha testing](https://cutboldstudio.pages.dev/#join-alpha). Invitations are sent in small batches when the build is ready; there is no fixed date. Selected testers will receive a download link and access key by email; free testing lasts 72 hours from first activation and may be extended.
- The current internal QA07 build has passed a native smoke test and 1440p60 export. Distribution still depends on wider native testing and release readiness. New title editing, cinematic text animation, frame counting and easier trimming/mixer controls are in development and not yet confirmed in a new EXE.

## Testing / Lab — completing the core editor
- Complete precise timeline editing, independent tracks, linked audio/video and predictable project recovery.
- Verify every available editing feature, including how it interacts with other functions. Finish local media-tool setup and caption model instructions.
- Test preview playback, seeking, audio and export on different Windows hardware, including longer projects.
- Refine the simplified modular interface, with advanced options on demand.
- Finish local Polish and English automatic caption validation, including custom vocabulary and word timing.

## In Alpha (internal builds)
- Media-to-timeline drag-and-drop, automatic video layers, direct preview controls and rounded corners.
- Transition duration adjustment, playback restart, safer project recovery and a clearer workspace.
- Internal desktop build validation including real editing, recoverable autosave, keyframe continuity, audio and MP4 export.

## Prototype / Lab — Smart Edit
- Early, limited prototype. Expand useful editing operations, editable plans and predictable undo; validate the workflow before making it available to Alpha testers. Not a finished Alpha feature.

## Prototype / Lab — Smart Reframe
- Separate, local selected-region tracking prototype for vertical reframing, demonstrated on procedural test footage. Not integrated into the editor.

## Planned — A smoother creator workflow
- Improve the multi-track timeline, navigation, shortcuts, keyframe editing and workspace layout.
- Refine audio controls, caption styling, effects, transitions and reusable presets.
- Test longer videos, phone footage, native 4K and 60 fps on a wider range of Windows hardware.
- Improve local export for long-form YouTube videos and vertical Shorts, with dependable quality and audio sync.

## Before distributing the Alpha build
- Complete stability, privacy and distribution checks.
- Prepare an installer and a clean offline setup, including local caption model support.
- Review applications and invite selected testers when the build is ready, collect feedback and fix the most important issues before a wider release.

## Planned — Later
- More interface customisation and editing tools.
- More language options, including further Polish subtitle and interface testing.
- Additional effect, transition and style packs.

I want CutBold to be an editor you can use on your own PC, on your own terms. I'd rather get the basics right than promise a date I cannot keep.

Share your editing needs in [Issues](https://github.com/muff0o/CutBoldStudio.app/issues).
