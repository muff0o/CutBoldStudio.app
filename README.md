<p align="center">
  <img src="assets/reelshot-mark.png" width="100" alt="CutBold Studio logo">
</p>

<h1 align="center">CutBold Studio</h1>
<p align="center">Edit on your terms.</p>
<p align="center">Windows | Built with Rust | Offline-first | In development</p>
<p align="center"><a href="https://cutboldstudio.pages.dev/">Official website & interactive preview</a></p>

## Want to test CutBold Studio?

**Alpha sign-ups for Windows are open.** I'd love feedback from first-time editors and experienced creators. Where did you get stuck? What would make your next edit easier?

[Apply for Alpha access on the official website](https://cutboldstudio.pages.dev/#join-alpha). Selected testers will receive a download link and access key by email. The free 72-hour test period starts with the first activation and may be extended. Applying does not guarantee an invitation; the editor is not yet available for public download. Please keep personal details out of GitHub issues.

## Why I'm building CutBold

I'm not a programmer. I'm building my own video editor because I want to make something I'd actually enjoy using.

I'm tired of subscriptions. I want users to have an editor of their own, learn it and use it without constantly paying. It should be easy to use, but still give you plenty of room to create.

I'm making this on my own and learning as I go. CutBold is still in development, but I'm taking it seriously.

## A look at an earlier internal build

![Actual earlier internal editor build](assets/editor-alpha.png)

*Screenshot from an earlier working Windows build, with the presented branding and sample filenames updated; layout and functionality are unchanged. The demo artwork was AI-generated.*

The internal Windows alpha supports multi-track editing, offline captions with an installed speech model, and local Full HD MP4 export. Drag clips onto the timeline, create layers automatically, move and scale objects in the preview, and adjust transitions directly on the timeline.

### Smart Edit

![Smart Edit showing the proposed changes before applying them](assets/smart-plan.png)

*Review the plan before changing the timeline.*

![Smart Edit confirmation for five clips](assets/smart-result.png)

*Moody Noir applied to five clips. One undo restores the previous look.*

### Color and transitions

![Original racing scene beside the Mono Contrast render](assets/color-proof.png)

*The same frame before and after Mono Contrast.*

![Start, midpoint and end of a Slide Left transition](assets/transition-proof.png)

*Three frames from a one-second Slide Left export.*

The source artwork was generated with AI. The color treatment and transition were rendered in CutBold.

### Smart Reframe (prototype)

I'm experimenting with local, motion-based framing of a user-selected region for vertical videos. [Watch the prototype demonstration on X](https://x.com/i/status/2136489010168013030). This is a separate prototype using procedural test footage, not yet integrated into the editor.

### Automatic captions (in progress)

I'm testing local Whisper recognition in Polish and English, including custom vocabulary, word timing and captions that follow the edited timeline. The language model runs on the user's computer. Quality and workflow validation are still in progress.

### Current status

An earlier internal Windows build passed 942 automated test checks across the Rust workspace, desktop backend, variable-frame-rate integrations and UI. In a real 640 × 360 desktop preview on my development PC, reverse playback improved from 2.00 to 60.00 fps with 1080p footage, and from 1.17 to 59.83 fps with 4K footage. Source Monitor, freeze and flip, reverse, range export and the audio mixer have also been tested in the packaged app. Automatic quality, proxy preparation, transitions and wider hardware validation still need work. There is no public download or announced release date yet. The QA07 recording build passed a native smoke test and 1440p60 export. New title editing, cinematic text animations, frame counting and easier trimming and mixer controls are in development and still require validation in the next native build.

## Follow the development

Watch the [CutBold Studio YouTube channel](https://www.youtube.com/@CutBoldStudio), follow development on [X](https://x.com/CutBoldStudio), or explore the [new website](https://cutboldstudio.pages.dev/).

[Development overview](https://github.com/muff0o/CutBoldStudio.app/blob/development/DEVELOPMENT.md) | [Latest devlog](DEVLOG_2026-12-29.md) | [Development updates](CHANGELOG.md) | [Roadmap](ROADMAP.md) | [Share feedback](CONTRIBUTING.md)

There is no public download yet. This repository is for following progress and sharing ideas.

## Support the project

My current goal is **$150** for AI coding tools to help me develop and test the editor. You can [support CutBold on Ko-fi](https://ko-fi.com/cutboldstudio) or [star the project on GitHub](https://github.com/muff0o/CutBoldStudio.app).

The source code is private for now. This repository is for development updates and feedback.

## Contact

reelshotstudio.app@gmail.com

Copyright 2026 CutBold Studio. All rights reserved.
