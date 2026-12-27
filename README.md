<!-- SECOURSES:START -->
<div align="center">

# pyrubberband: Pitch Shift and Time Stretch Audio in Python

**A small Python wrapper for Rubber Band that changes the pitch or the speed of audio. The SECourses Whisper-WebUI Premium installer uses exactly this copy.**

<a href="https://www.patreon.com/posts/145395299"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click"></a>
<a href="https://furkangozukara.com/apps/whisper-webui-premium-fast-speech-to-text-transcription-app-1-click/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=yzNhkC3aQuA"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click](https://www.patreon.com/posts/145395299)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [jhj0517/pyrubberband](https://github.com/jhj0517/pyrubberband)

pyrubberband, first published by bmcfee, gives Python two functions: one shifts the pitch of a recording, the other stretches its time. The work is done by the Rubber Band command line program.

This fork holds the version with updated dependencies from the Whisper-WebUI developer jhj0517. The Whisper-WebUI Premium installer downloads it from here at a fixed commit, so the app keeps working when other packages change.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=yzNhkC3aQuA"><img src="https://img.youtube.com/vi/yzNhkC3aQuA/maxresdefault.jpg" width="100%" alt="An Easy Way to Get SRT Subtitles From Your Videos on Windows: Whisper-WebUI Premium"></a><br><a href="https://www.youtube.com/watch?v=yzNhkC3aQuA"><b>An Easy Way to Get SRT Subtitles From Your Videos on Windows: Whisper-WebUI Premium</b></a><br><a href="https://furkangozukara.com/videos/turn-any-video-into-subtitles-in-seconds-on-your-pc-whisper-webui/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=4lAk6sf1qF8"><img src="https://img.youtube.com/vi/4lAk6sf1qF8/maxresdefault.jpg" width="100%" alt="Huge Subtitle Upgrade: Canary Qwen 2.5B Speech-to-Text App With SRT, VTT, TXT, TSV, LRC"></a><br><a href="https://www.youtube.com/watch?v=4lAk6sf1qF8"><b>Huge Subtitle Upgrade: Canary Qwen 2.5B Speech-to-Text App With SRT, VTT, TXT, TSV, LRC</b></a><br><a href="https://furkangozukara.com/videos/the-new-best-ai-subtitle-model-canary-qwen-2-5b-tested-against/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click](https://furkangozukara.com/apps/whisper-webui-premium-fast-speech-to-text-transcription-app-1-click/): Whisper-WebUI Premium turns video or audio into subtitles in 100 languages; its INT8 engine transcribed a 1 hour 29 minute lecture in 32 seconds.
- [Whisper-WebUI Premium Guide: Transcribe 10 Minutes in 4 Seconds](https://furkangozukara.com/apps/whisper-webui-premium-guide-transcribe-10-minutes-in-4-seconds/): Whisper-WebUI Premium turns video and audio into subtitles and transcripts on Windows; this full guide covers 3 engines, 6 export formats and batch folders.
- [AI Text to Speech (TTS), Voice Cloning & Speech to Text Tutorials](https://furkangozukara.com/playlists/tts-tutorials/): Generate natural speech from text and clone a voice from a short sample on your own PC.
- [Voice, Text-to-Speech, Transcription and Music AI](https://furkangozukara.com/topics/voice-tts-music/): Ultimate TTS and voice cloning, IndexTTS, RVC, Whisper-WebUI transcription, ACE-Step and LeVo song generators, MMAudio and other audio apps.

## 🧩 Related SECourses apps and posts

- **[Whisper-WebUI Premium Guide: Transcribe 10 Minutes in 4 Seconds](https://www.patreon.com/posts/171162110)**: Whisper-WebUI Premium turns video and audio into subtitles and transcripts on Windows; this full guide covers 3 engines, 6 export formats and batch folders. ([guide](https://furkangozukara.com/apps/whisper-webui-premium-guide-transcribe-10-minutes-in-4-seconds/))
- **[ACE-Step 1.5 XL Premium: Music & Song Generator With 1-Click Install](https://www.patreon.com/posts/157675060)**: ACE-Step 1.5 XL Premium generates full songs locally with the Turbo, SFT and Base models; the V8 INT8 update makes SFT and Base songs up to 1.9x faster. ([guide](https://furkangozukara.com/apps/ace-step-1-5-xl-premium-music-song-generator-with-1-click-install/))

## ❓ Questions and answers

**Which SECourses app uses pyrubberband?**

[Whisper-WebUI Premium](https://www.patreon.com/posts/145395299), our speech to text and subtitle app. Its 1-click installer sets the package up for you.

**Do I need Rubber Band itself?**

Yes, if you use this package on its own. It calls the Rubber Band command line program, which has to be installed on the computer.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# pyrubberband
[![PyPI](https://img.shields.io/pypi/v/pyrubberband.svg)](https://pypi.python.org/pypi/pyrubberband)
[![Build Status](https://travis-ci.org/bmcfee/pyrubberband.svg)](https://travis-ci.org/bmcfee/pyrubberband)
[![Coverage Status](https://coveralls.io/repos/bmcfee/pyrubberband/badge.svg?branch=testing&service=github)](https://coveralls.io/github/bmcfee/pyrubberband?branch=testing)
[![GitHub license](https://img.shields.io/github/license/bmcfee/pyrubberband.svg)]()
[![Documentation Status](https://readthedocs.org/projects/pyrubberband/badge/?version=latest)](http://pyrubberband.readthedocs.org/en/latest/?badge=latest)

A python wrapper for [rubberband](http://breakfastquay.com/rubberband/).

For now, this just provides lightweight wrappers for pitch-shifting and time-stretching.

All processing is done via the command-line through files on disk.  In the future, this could be improved
by directly wrapping the C library instead.

Install Rubberband on OS X
--------------------------

```
brew install https://gist.githubusercontent.com/faroit/b67c1708cdc1f9c4ddc9/raw/942bbedded22f05abab0d09b52383e7be4aee237/rubberband.rb
```

Example usage
-------------

```python

>>> import soundfile as sf
>>> import pyrubberband as pyrb
>>> # Read mono wav file
>>> y, sr = sf.read("test.wav")
>>> # Play back at double speed
>>> y_stretch = pyrb.time_stretch(y, sr, 2.0)
```
