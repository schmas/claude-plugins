# skillbox

A set of general-purpose skills. Add a new skill as `skills/<name>/SKILL.md`.

## Install

```sh
/plugin install skillbox --marketplace schmas/claude-plugins
```

| Skill | Use it for |
|---|---|
| [`media-processing`](./skills/media-processing/SKILL.md) | Video and audio with FFmpeg, images with ImageMagick, background removal with RMBG. Has helper scripts in `scripts/`. |

Call a skill with `/skillbox:<name>`, or let Claude pick it from the description.

## Requirements for media-processing

```sh
brew install ffmpeg imagemagick
npm install -g rmbg-cli
```
