<p align="center">
  <img src="assets/cutbold-mark.png" width="100" alt="CutBold Studio logo">
</p>

<h1 align="center">CutBold Studio</h1>
<p align="center">Edit on your terms.</p>
<p align="center">Offline video editor for Windows | In development</p>
<p align="center"><a href="https://cutboldstudio.pages.dev/">Official website & interactive preview</a></p>
<p align="center"><a href="https://github.com/muff0o/CutBoldStudio.app/discussions">Community & development updates</a> · <a href="https://github.com/muff0o/CutBoldStudio.app/discussions/2">Share your ideas</a></p>

## Alpha sign-ups are now open!

[![Watch the official CutBold Studio Alpha trailer](https://i.ytimg.com/vi/p4iV-BkP3B8/maxresdefault.jpg)](https://www.youtube.com/watch?v=p4iV-BkP3B8)

[Watch the trailer on YouTube](https://www.youtube.com/watch?v=p4iV-BkP3B8)

### Hey everyone!

After months of hard work, a big day has finally arrived for me! I’d like to invite you to sign up for the free alpha version. You’ll be getting the most polished application I’m capable of building. I’m looking for your feedback, reports on any crashes (though I hope there won’t be any!), and suggestions for new features!

You can sign up on the website - [https://cutboldstudio.pages.dev/](https://cutboldstudio.pages.dev/#join-alpha)

Thanks in advance for any help—simply signing up for the alpha and sharing your thoughts is a huge contribution! When will it go live? I’m not sure yet; there are still a few features I’m working on whenever I have a spare moment. I’m aiming to have it ready by the end of January, but I can’t make any promises.

**Big shout-out to you all!**

(this is still an alpha version)

## Edit offline. Keep control.

Your footage stays on your Windows PC. Cut, mix and add animated text without uploading video files to a server. Local editing in the internal Alpha does not require a mandatory account or subscription. The pricing model for the full release will be announced after Alpha. CutBold uses a Rust-powered engine; wider hardware and stability testing is still in progress.

## Why I'm building CutBold

I'm not a programmer. I'm building my own video editor because I want to make something I'd actually enjoy using.

I'm tired of subscriptions. I want users to have an editor of their own, learn it and use it without constantly paying. It should be easy to use, but still give you plenty of room to create.

I'm making this on my own and learning as I go. CutBold is still in development, but I'm taking it seriously.

## Real progress, not promises

- **942 automated checks passed** in an earlier internal Windows build across Rust, desktop backend, integration and UI checks.
- **4K source reverse preview: 1.17 → 59.83 fps.** Measured on the development PC in a 640 × 360 preview, not full-resolution 4K playback or export; hardware and project dependent.
- **Smart Edit (prototype / Lab):** an early experiment in reviewing proposed changes before applying them. A limited five-clip colour-look demonstration exists; the wider workflow is incomplete and unverified.

[Read the measurement and development notes](DEVLOG_2026-12-27.md).

## In Alpha (internal) — a look at an earlier build

![Actual earlier internal editor build](assets/editor-alpha.png)

*Screenshot from an earlier working Windows build, with the presented branding and sample filenames updated; layout and functionality are unchanged. The demo artwork was AI-generated.*

The internal Windows alpha supports multi-track editing, local Full HD MP4 export, and initial offline caption functionality with an installed speech model under ongoing validation. Drag clips onto the timeline, create layers automatically, move and scale objects in the preview, and adjust transitions directly on the timeline.

### Prototype / Lab — Smart Edit

**Early, limited prototype; not a finished or validated Alpha feature.**

![Smart Edit showing the proposed changes before applying them](assets/smart-plan.png)

*Early prototype of a proposed editing plan.*

![Smart Edit confirmation for five clips](assets/smart-result.png)

*Limited five-clip Moody Noir demonstration. Reliability, editing coverage and undo still need thorough validation.*

### Color and transitions

**In Alpha (internal)**

![Original racing scene beside the Mono Contrast render](assets/color-proof.png)

*The same frame before and after Mono Contrast.*

![Start, midpoint and end of a Slide Left transition](assets/transition-proof.png)

*Three frames from a one-second Slide Left export.*

The source artwork was generated with AI. The color treatment and transition were rendered in CutBold.

### Prototype / Lab — Smart Reframe

I'm experimenting with local, motion-based framing of a user-selected region for vertical videos. [Watch the prototype demonstration on X](https://x.com/i/status/2136489010168013030). This is a separate prototype using procedural test footage, not yet integrated into the editor.

### Testing / Lab — Automatic captions

I'm testing local Whisper recognition in Polish and English, including custom vocabulary, word timing and captions that follow the edited timeline. The language model runs on the user's computer. Quality and workflow validation are still in progress.

**Latest lab update (December 30):** I'm planning to switch to TinyASR after comparing it with Whisper Base on real Polish and English speech. Native Windows integration and workflow validation are still pending. [Read the test update](https://github.com/muff0o/CutBoldStudio.app/discussions/3).

### Current status and planned work

An earlier internal Windows build passed 942 automated test checks across the Rust workspace, desktop backend, variable-frame-rate integrations and UI. In a real 640 × 360 desktop preview on my development PC, reverse playback improved from 2.00 to 60.00 fps with 1080p footage, and from 1.17 to 59.83 fps with 4K footage. Source Monitor, freeze and flip, reverse, range export and the audio mixer have also been tested in the packaged app. Automatic quality, proxy preparation, transitions and wider hardware validation still need work. There is no public download or announced release date yet. The QA07 recording build passed a native smoke test and 1440p60 export. New title editing, cinematic text animations, frame counting and easier trimming and mixer controls are in development and still require validation in the next native build.

## Follow the development

Watch the [CutBold Studio YouTube channel](https://www.youtube.com/@CutBoldStudio), follow development on [X](https://x.com/CutBoldStudio), or explore the [new website](https://cutboldstudio.pages.dev/).

[Development overview](https://github.com/muff0o/CutBoldStudio.app/blob/development/DEVELOPMENT.md) | [Latest devlog](DEVLOG_2026-12-29.md) | [Development updates](CHANGELOG.md) | [Roadmap](ROADMAP.md) | [Share feedback](CONTRIBUTING.md)

There is no public download yet. This repository is for following progress and sharing ideas.

## Fund the Windows build

CutBold Studio is built independently. Optional support helps with development tooling, testing and preparing the Windows Alpha. Support is voluntary; local editing in Alpha is not paywalled. [Support on Ko-fi](https://ko-fi.com/cutboldstudio), [follow on Patreon](https://patreon.com/CutBoldStudio) or [star the project](https://github.com/muff0o/CutBoldStudio.app). [Funding & transparency](DEVLOG_2026-12-29.md#funding--transparency).

The source code is private for now. This repository is for development updates and feedback.

## Contact

Contact [@CutBoldStudio on X](https://x.com/CutBoldStudio). For feedback and questions, use [GitHub Discussions](https://github.com/muff0o/CutBoldStudio.app/discussions). Report reproducible non-security bugs in [GitHub Issues](https://github.com/muff0o/CutBoldStudio.app/issues). Please keep personal information private.

Copyright 2026 CutBold Studio. All rights reserved.
