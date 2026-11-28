# Video Toolkit plugin for Claude Code

27 video skills and 3 commands in one plugin. Each skill loads only when a request needs it.

## Install

From a GitHub repo (after pushing this folder):
    claude plugin marketplace add <github-user>/video-toolkit-plugin
    claude plugin install video-toolkit@video-toolkit

From a local folder or unzipped copy:
    claude plugin marketplace add /path/to/video-toolkit-plugin
    claude plugin install video-toolkit@video-toolkit

Restart Claude Code. Update later with: claude plugin update video-toolkit

If the separate hyperframes, video-studio or brag plugins are installed, uninstall them so two copies don't answer the same request.

## What's inside
Start: hyperframes (entry point for any HyperFrames video).
Workflows: product-launch-video, faceless-explainer, pr-to-video, music-to-video, talking-head-recut, embedded-captions, motion-graphics, slideshow, figma, remotion-to-hyperframes, general-video, brag.
Building blocks: hyperframes-core, hyperframes-animation, hyperframes-keyframes, hyperframes-creative, hyperframes-registry, hyperframes-audio, hyperframes-cli, hyperframes-studio, media-use.
Narrated pipeline: video-studio, vo-pipeline, comp-craft, mix-master, video-making.
Commands: /video-new, /video-setup, /video-ship.

## Needs
Node 20+, ffmpeg and ffprobe, npx hyperframes; Python 3 with faster-whisper for the narrated pipeline. Run /video-setup to check.
