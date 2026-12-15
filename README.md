<picture>
  <source media="(max-width: 600px)" srcset="./assets/branding/mobile.svg">
  <img src="./assets/banner.svg" width="100%" alt="Nexora Studio — Connect. Create. Control.">
</picture>

# Nexora Studio

**Proprietary Windows 11 desktop application · In development**

A creator preparing several videos at once needs to know which cut is ready, which job is waiting, and which file still needs review. When those answers live in separate tools, it’s easy to hand off the wrong version.

Nexora Studio is designed to bring authorized media preparation, quality checks, job queues, and physical Android device management into one local workspace.

## What works today

The application launches a native PySide6 interface and stores settings in a local SQLite database. The foundation includes navigation, window state, and validation checks. The product is still under development.

**Foundation** · Python 3.13, PySide6 (Qt 6), SQLite, SQLAlchemy. Development includes Google Antigravity IDE.

## Planned work

| Area | Intended capability |
| --- | --- |
| Media | Inspect files with FFprobe and prepare video with FFmpeg. |
| Operations | Track queued jobs and surface items that need review. |
| Devices | Connect authorized Android devices using ADB and scrcpy. Validate on physical hardware. |
| Content intelligence | Use Google Gemini for AI-assisted content and search optimization. The AI and SEO integrations will use Google services exclusively. |
| Distribution | Compile with Nuitka and verify an NSIS installer on Windows 11. |

These integrations are planned. No production installer is available here.

## Ownership

This repository is a public product overview. Source code, internal workflows, and business data remain private. All rights reserved.

[Faraz Harraj](https://github.com/FarazHarraj) · [Portfolio](https://github.com/FarazHarraj/portfolio)
