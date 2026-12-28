# Wicked Crimes — Session Notes
**Date:** 2026-12-27
**Scope:** Amazon Fire TV submission close-out, Google Play closed-testing setup, local media/motion dev-stack install + verification, Wicked Crimes public-link audit.

> **Note on timestamps:** The chat session itself does not expose a clock-time per message. Every timestamp below is a *real, logged* timestamp pulled directly from the Amazon Developer Console or Google Play Console at the time it was checked — nothing here is invented. Steps with no system-logged timestamp are listed in the order they happened instead.

---

## 1. Amazon Fire TV App — Submission Finalized

**App:** Wicked Crimes (Fire TV)
**SKU:** `com.wickedcrimes.watch`
**App ID:** `[redacted Amazon ID]`
**Release ID:** `[redacted Amazon ID]`

| Logged time (Amazon's own log) | Event |
|---|---|
| 05:56 PM PST, Dec 27, 2026 | App Submission Successful — submitted for review |
| 05:56 PM PST, Dec 27, 2026 | App Submission Under Review — estimated to go live before **06:00 PM PST, Jan 1, 2027** |

What was confirmed this session:
- The "Account Identity Verification Required" banner is **gone** — James's ID submission cleared it. It did **not** block this submission (it only matters later for payouts).
- No Vega OS release track exists or is owed — "Vega" on Amazon's console is only an unrelated search-category tab. This app has exactly one release track (Fire OS), already submitted.
- Release Tracks page confirms status **"In Review."**

---

## 2. Roku Channel (for reference, completed in a prior session)

- Channel ID: `[redacted]`
- Status: submitted, scheduled to publish **Jan 6, 2027**.

---

## 3. Google Play — Closed Testing (Android phone app)

**Developer account:** Wicked Crimes (`[redacted email]`), Play Console account ID `[redacted]`
**App:** Wicked Crimes, app ID `[redacted]`, package `wickedcrimes.com`
**Track:** Closed testing → **Alpha** (release `1.0.3 — Wicked Crimes branding`)

- Tester email list: **"Wicked Crimes publisher testing"** — currently **1 of 12** testers opted in.
- Google requires **12 testers for 14 straight days** before "Apply for production" unlocks.
- **Universal join link** (same link for every tester, gated by list membership, not by the URL):
  `https://play.google.com/apps/testing/wickedcrimes.com`
- **How it actually works:** adding an email to the tester list does **not** send an automatic invite. A person's Google account must be on the list *before* that link will show them anything but "App not available." Sharing the link publicly before someone is added will look broken — that's expected, not a bug.
- Outstanding, unrelated Play Console item noticed: Google is requiring a **"Declare your trader status"** disclosure by **February 2027** or the developer profile/apps get pulled globally. Not done yet — needs James's own input (trader/non-trader status + public profile details).

---

## 4. Wicked Crimes — Public Links Audit (for promotion)

**Confirmed live:**
- Website: `https://wickedcrimes.com`
- Podcast — Apple Podcasts: `https://podcasts.apple.com/podcast/id1896548251`
- Podcast — Spotify: `https://open.spotify.com/show/033eH1d99mbu0UUyDFuRK3`
- Podcast — YouTube playlist: `https://www.youtube.com/playlist?list=PLPyFX_HH-7Q9f_qjfbWlq4PToAK3e4c0U` (owner: `[redacted email]`)

**Not public yet (no working link exists until these events happen):**
- Android app general public page — unlocks once the app exits closed testing into production.
- Amazon Fire TV app page — unlocks on approval (~Jan 1, 2027).
- Roku Channel Store page — unlocks on certification (~Jan 6, 2027).

**Checked and found nothing connected:** no YouTube channel, TikTok, Instagram, or X/Twitter account is linked in any tool available this session (vidIQ shows zero connected channels/socials for this account). If these exist elsewhere, they need to be supplied directly.

---

## 5. Local Media/Motion Dev Stack — Installed & Verified

**Location:** `C:\Users\[redacted]\WickedHub\media-motion-stack`
**Why:** to support the Remotion/HyperFrames-based motion-graphics tooling already used for Wicked Crimes video production.

### Environment found already on the machine (not installed by this session)
- Node.js `v26.15.1`, npm `11.20.0`
- Python `3.12.10`
- FFmpeg `9.1` (essentials build, gyan.dev)

### Commands run, in order, with what each one does

```powershell
# Create the project folder and initialize an npm package in it
New-Item -ItemType Directory -Force -Path "C:\Users\[redacted]\WickedHub\media-motion-stack"
Set-Location "C:\Users\[redacted]\WickedHub\media-motion-stack"
npm init -y
```

```powershell
# Install the motion-graphics stack: Remotion (video-from-React renderer) + its CLI,
# React/React-DOM (Remotion's rendering engine), Three.js (3D) and Motion (animation library)
npm install remotion @remotion/cli @remotion/cli react react-dom three motion
```

```powershell
# npm blocked esbuild's install script by default (a security gate on postinstall scripts).
# esbuild is a dependency Remotion's tooling needs; this approves its postinstall so it can
# fetch its platform-specific binary.
npm install-scripts ls
npm install-scripts approve esbuild
```

```powershell
# Install Manim (Python animation/explainer-video library), used for diagram-style motion graphics
pip install manim
```

```powershell
# Verify Manim actually imports (not just "installed", but working)
python -c "import manim; print('manim', manim.__version__, 'import OK')"
```

```powershell
# Verify the Remotion CLI resolves and report exact installed versions of every package
npx remotion versions
npm list remotion @remotion/cli three motion react react-dom --depth=0
```

```powershell
# The real proof: render an actual test video through the full pipeline
# (src/index.jsx registers a 1-second 1280x720 30fps composition defined in src/Test.jsx)
npx remotion render src/index.jsx Test out/test.mp4
```

```powershell
# Verify the rendered file is a genuine, valid video (not just "a file got created")
ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 "C:\Users\[redacted]\WickedHub\media-motion-stack\out\test.mp4"
```

### Verified result (ffprobe output, i.e. hard evidence, not a guess)
```
codec_name=h264
width=1280
height=720
r_frame_rate=30/1
duration=1.000000
size=123843
```

### Exact versions installed
| Package | Version |
|---|---|
| remotion | 4.0.551 |
| @remotion/cli | 4.0.551 |
| react | 19.3.1 |
| react-dom | 19.3.1 |
| three | 0.188.0 |
| motion | 15.0.3 |
| manim (pip) | 0.22.1 |

### Deliberately skipped
Two items referenced from a photo of a different, unrelated session ("Remocn", "Vibe Motion") were **not** installed — no verifiable, confirmed source for either could be read from that photo, and this project's own rule (`wicked-hub-hyperframes-core`) is to never pull in an unverified external repo. If these are real tools James wants, they need the actual repo link supplied directly.

---

## Open items (need James or further direction, not done by this session)

1. Google Play "Declare your trader status" — due Feb 2027, needs James's own account details.
2. Amazon Identity Verification for payouts — James already submitted his ID (confirmed cleared for app submission purposes).
3. Closed-testing tester list is at 1/12 — needs real tester emails supplied to fill it out.
4. No YouTube/TikTok/Instagram/X accounts found connected anywhere in this session's tools — confirm whether these exist and where.
