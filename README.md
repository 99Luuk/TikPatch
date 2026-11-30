![TikPatch: upload to TikTok without the quality loss](assets/card.png)

A Claude Code plugin that gets TikTok to post your video at the quality you exported, instead of TikTok's own re-encode (often 540p at about 1 Mbps).

TikPatch changes only the MP4 container of your video. It points the last 85 milliseconds of audio to a few special AAC frames that only describe the channel layout (the same frames TikQuick's "Orion" method writes). Uploaded through TikTok Web, a file patched this way is served to viewers exactly as you uploaded it, and the post keeps its clickable original sound. Your video is never re-encoded.

## What it does

1. **Checks your video:** codec, resolution, bitrate, HDR and audio.
2. **Makes a delivery file if needed:** 1080p H.264 at 3.3 Mbps (two-pass), iPhone HDR converted to SDR, rotation fixed. An export that's already right is left alone.
3. **Patches it** and confirms the patch is in place.
4. **Tells you how to upload:** TikTok Web on a computer, without a TikTok sound or edits.
5. **Checks the posted video** from its link: did TikTok serve your exact file, or re-encode it?

## The one rule

Don't add a TikTok sound or edit the video in TikTok. Put your music in the export itself: the post then gets a clickable "original sound" page. Adding a TikTok library sound, or uploading through the phone app, made TikTok re-encode the video in every test.

The older method (`--variant tail-pce`, the default before v0.2) also keeps full quality but gives the post no sound page.

## Install

```bash
claude plugin marketplace add 99Luuk/TikPatch
claude plugin install tikpatch@tikpatch
```

## Use

Ask in your own words, for example:

```
make ~/Movies/edit.mp4 TikTok ready
did TikTok keep my quality? https://www.tiktok.com/@you/video/123
```

You can also call it directly with `/tikpatch:tikpatch`.

## Requirements

TikPatch works in Claude Code, because it reads and writes video files on your computer.

- **Python 3.8 or newer** for the patch (standard library only)
- **ffmpeg and ffprobe** for checking and converting videos
- **yt-dlp**, only for checking a posted video

## What it runs and connects to

- **`scripts/tikpatch.py`**, a readable Python script in this plugin. It reads your video and writes a patched copy next to it. It never overwrites your files and never uploads anything.
- **ffprobe and ffmpeg** on your computer, to read video details and make a delivery file.
- **yt-dlp**, only when you ask to check a posted video. It downloads that public TikTok post from tiktok.com into a `tiktok_check` folder, so it can be compared with your file.
- If a tool is missing, Claude suggests an install command (Homebrew or pip) and runs it only with your OK.

TikPatch doesn't upload your video. You upload it to TikTok yourself.

## Privacy

TikPatch collects, stores and sends no personal data. Your videos stay on your computer. The only network request it makes is the optional download of your own public TikTok post, described above.

## What was tested

In November 2026, every patched video uploaded through TikTok Web passed through untouched, checked frame by frame, from 1080p up to 4K at 60 fps. The default method was verified byte-for-byte on a real post at 1080p60 and 3.3 Mbps, with its sound page intact. Uploads through the phone app, posts with a TikTok sound and unpatched files were all re-encoded. These results come from a small number of accounts.

## Caveats

- TikPatch relies on a quirk in how TikTok processes uploads. TikTok can change that at any time.
- With passthrough, viewers get your exact file with no lower-quality fallback. TikPatch exports 1080p at 3.3 Mbps by default: about what TikTok serves for its best-looking videos, and it streams smoothly everywhere. Ask for a higher bitrate if you want one.
- TikPatch is an independent project. It is not affiliated with or endorsed by TikTok or ByteDance.

## License

MIT
