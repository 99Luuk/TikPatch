---
name: tikpatch
description: Get TikTok to post a video at full quality instead of re-encoding it (TikTok often cuts uploads to 540p at about 1 Mbps), while keeping a clickable sound page. Checks the video, makes a proper delivery file with ffmpeg when needed (1080p H.264 at 3.3 Mbps, SDR, tone-maps iPhone HDR), patches it with the bundled tikpatch.py (default "inband-lfe", the in-band LFE container patch TikQuick's Orion method uses; the older "SL/SR quality method" is still available), gives the TikTok Web upload rules, and checks a posted TikTok link for passthrough vs re-encode. Use this whenever someone wants to export, prepare or upload a video for TikTok, says TikTok makes their videos blurry or compressed, mentions tikpatch, passthrough, SL/SR, TikQuick or CompressBase, or asks whether a TikTok post was re-encoded, even if they only say "make this TikTok ready".
compatibility: Needs local file and shell access (Claude Code). python3 3.8+ is required; ffmpeg/ffprobe for checking and encoding; yt-dlp only for checking a posted video.
---

# tikpatch

TikTok re-encodes almost every upload, often down to 540p at around 1 Mbps. The bundled
`scripts/tikpatch.py` rewrites only the MP4 container of a video, never the video itself.
The default variant, **inband-lfe**, re-points the last 4 audio frames (about 85 ms at the
very end) to AAC frames that hold only a program config element with two LFE channels, the
same frames TikQuick's "Orion" method writes. Uploaded through TikTok Web, a file patched this
way is served to viewers byte-for-byte as uploaded, **and the post keeps a clickable
"original sound" page**.

The older **tail-pce** variant (silent tail whose last frames declare Side Left / Side Right)
also passes through, but its posts get no sound page. Use it only if the user asks for it or
inband-lfe stops working.

Because TikTok then serves the file exactly, with no lower-quality fallback versions, the export
*is* the final quality. So most of the work is making the right file before the patch, and
checking the post afterwards.

`SKILL_DIR` below means the folder this SKILL.md is in.

## Say this once, up front

The post keeps a clickable original sound, but the user must **not add a TikTok sound**: in
testing, adding any TikTok library sound (web or app) made TikTok re-encode the video. Their
own music has to be in the exported file.

## Tools

Check with `command -v python3 ffmpeg ffprobe yt-dlp`.

- **python3 3.8+**: required. tikpatch uses only the standard library.
- **ffmpeg / ffprobe**: for checking and encoding. Without them you can still patch a file the
  user says is a finished H.264 export, but tell them it wasn't checked.
- **yt-dlp**: only for step 5. Mac: `brew install yt-dlp`; elsewhere `python3 -m pip install --user yt-dlp`.

Install things only with the user's OK.

## 1. Probe the input

```bash
ffprobe -v error -show_entries format=format_name,duration,bit_rate:stream=index,codec_type,codec_name,profile,width,height,avg_frame_rate,bit_rate,pix_fmt,color_transfer,color_primaries,channels,sample_rate:stream_side_data=rotation -of json INPUT
```

Extra data streams (iPhones add several) are harmless; the encode drops them.

## 2. Decide: patch as is, or make a delivery file first

Re-encoding costs a generation of quality, so only do it when the file has a problem that the
patch would deliver straight to viewers. Patch as is when every row holds:

| Check | Ready to patch | Why |
|---|---|---|
| Video codec | H.264 | the only codec verified to pass through |
| Color | SDR: transfer `bt709` or not set | HDR (`smpte2084` = PQ, `arib-std-b67` = HLG, iPhone default) is served unconverted and looks wrong on most phones |
| Resolution | short side 1080 | see below |
| Video bitrate | 3-60 Mbps | no fallback tier: above ~60 Mbps viewers stutter and buffer (a 275 Mbps upload was unplayable) |
| Frame rate | 60 or less | |
| Audio | exactly one AAC-LC stereo track | tikpatch refuses anything else |
| Container | MP4, not fragmented | tikpatch refuses MOV audio descriptions and fragmented MP4 |

Resolution and bitrate: 1080p at 3.3 Mbps is the default. It's about what TikTok serves for its
best-looking re-encodes (setup videos with millions of views were served as HEVC at 0.6-3.3
Mbps), costs only ~2 VMAF points against 10 Mbps on real footage, and streams easily with no
fallback tier. 1080p at 10-30 Mbps, 1440p at 40 and 4K at 50 also passed through but are
harder to stream. Keep higher bitrates or 1440p/4K only when the user asks for them.

When rows fail, fix only what is needed. Exact commands are in `references/encoding.md`:

- **Only audio or container is off** (mono, HE-AAC, PCM, no audio, several audio tracks, `.mov`,
  fragmented): keep the video as is (`-c:v copy`) and fix the audio or remux.
- **Anything about the video is off**: full delivery encode. H.264 High, short side 1080,
  two-pass 3.3 Mbps, bt709 SDR (tone-map HDR first), constant frame rate, AAC-LC 256k 48 kHz
  stereo, `+faststart`.
- **Bitrate far above ~4 Mbps on an otherwise fine file**: patching as is works too; re-encode
  to 3.3 Mbps only if the user wants the default.
- **Several audio tracks**: ask which one to keep unless it's obvious (e.g. one is silent).

Re-encoding can't fix a weak source. If the source is below 1080p or below about 3 Mbps,
upscaling or raising the bitrate adds no detail: patch it as is and tell the user the source
limits the quality.

Tell the user in one line what you'll do and why, for example: "It's 4K iPhone HDR, so I'm
making a 1080p SDR delivery file first; uploaded as is it would look washed out." Write new
files next to the input (or where the user says) and never overwrite the original.

After an encode, check the delivery file before patching: ffprobe it (codec, 1080 short side
in the right orientation, bt709, one AAC stereo track), and for rotated or HDR sources grab one
frame (`ffmpeg -ss 1 -i DELIVERY.mp4 -frames:v 1 -vf scale=360:-2 check.jpg`) and look at it.
It should be upright with natural colors, not grey or washed out. Rotation mistakes are easy to
make with hardware decoding and invisible in ffprobe.

## 3. Patch

```bash
python3 "$SKILL_DIR/scripts/tikpatch.py" patch DELIVERY.mp4
```

This writes `DELIVERY_inband-lfe.mp4`. The default variant is the right one for real posts.
`--variant tail-pce` is the older method without a sound page; the other variants exist only
for re-testing (`references/testing.md`). tikpatch refuses to overwrite files, refuses files it
already patched, and explains any other refusal with a fix command. Follow that rather than
working around it.

Confirm with `python3 "$SKILL_DIR/scripts/tikpatch.py" inspect DELIVERY_inband-lfe.mp4`: it
must show `in-band LFE PCE tail: yes` (for tail-pce: `SL/SR side-channel desc: yes`). Then tell
the user which file to upload and its resolution, frame rate, bitrate and size.

A full ffmpeg decode of an inband-lfe file ends with an error like `Input channel layout '2
channels (LFE+LFE2)' is not supported`. That is the last 85 ms of PCE-only frames and is
expected; the video and the rest of the audio decode normally, and TikTok accepts the file.

## 4. Upload rules

The user does the upload. Give them these:

- Upload the `_inband-lfe.mp4` file on **TikTok Web, from a computer**. Not the phone app: the
  app rebuilds the audio before uploading, which strips the patch. Every app upload in testing
  was re-encoded, even with no sound added.
- Don't add a TikTok sound, and don't trim, crop, add text, stickers, effects or filters in
  TikTok's editor. Caption, hashtags, cover and privacy settings are fine.
- Don't pass the file through anything that recompresses it (messaging apps, some cloud
  uploads) on the way to the upload.
- Keep the patched file: the check in step 5 needs it.

## 5. Check a posted video

When the user shares the TikTok link. Quick check, no download:

```bash
yt-dlp -F "TIKTOK_URL"
```

- A single video format called `play` at the uploaded resolution (plus `download`, and an
  `audio` entry when there is a sound page) → passthrough.
- Several video formats (`bytevc1_1080p_…`, `bytevc1_720p_…`, `h264_540p_…`) → re-encoded.
- The sound artist no longer tells you anything: inband-lfe posts have the uploader as artist
  (clickable "original sound"); only tail-pce posts show artist `NA`.

Definitive check, comparing the actual video frames:

```bash
mkdir -p tiktok_check && yt-dlp -f play -o "tiktok_check/%(id)s.%(ext)s" "TIKTOK_URL"
python3 "$SKILL_DIR/scripts/tikpatch.py" compare UPLOADED_inband-lfe.mp4 tiktok_check/ID.mp4
```

`PASSTHROUGH` means TikTok serves the exact frames (for inband-lfe the whole downloaded file is
usually byte-identical to the upload: `shasum` both). Compare against the exact file that was
uploaded: any other file reads as `RE-ENCODED` even when the post passed through. If that file
is gone, run `inspect` on the download instead: an intact `in-band LFE PCE tail` or SL/SR
side-channel means passthrough, because TikTok's own encodes never keep them.

If yt-dlp says the video is unavailable or "Your IP address is blocked", TikTok isn't serving
that post publicly. Either the post is private, "Only me" or held for review, or the whole
account is private or restricted. Ask the user to check both. If links from other accounts
fail too, yt-dlp is probably outdated (TikTok breaks it often): update it with
`brew upgrade yt-dlp` or `python3 -m pip install -U yt-dlp`.

Results were the same 2 minutes and 1 hour after posting, so the check can run any time. If a
post was re-encoded, look for causes in this order: uploaded through the app; a sound or edit
was added in TikTok; the unpatched file was uploaded; TikTok changed its pipeline (re-test with
the matrix in `references/testing.md`).

Report what the tool output says. Never call a post passthrough without a check.

## Stay on the proven path

- Use tikpatch's `patch` command, not hand-made container edits. Other tricks were tested and
  failed: an audio-track swap was re-encoded, and video streams padded with dummy samples (a
  trick from another tool) got four posts held on "Only me", with no way to publish them. An
  improvised variation risks the user's posts and account.
- Don't edit `tikpatch.py`. It was checked across dozens of uploads.
- This relies on a quirk in TikTok's pipeline that TikTok can change any day. Say so if the
  user is planning around it.
