YT Unstuck

A Chrome extension that fixes YouTube's infinite loading loop when using uBO Lite.

The problem

Sometimes a YouTube video never starts:

The loading spinner keeps spinning
The time jumps from 0:00 / 0:00 to 0:00 / x:xx and back, over and over

Behind the scenes, YouTube keeps rejecting the playback with "This content isn't available, try again later" and the player retries in an endless loop.

The manual fix (that this replaces)

Open DevTools (F12) → switch to mobile view → switch back. The video starts playing.

Testing each part of mobile view separately showed that the part that matters is the user agent. When YouTube's requests look like they come from a phone, the loop doesn't happen.

What this extension does

It sends YouTube's requests and video streams with an Android phone user agent. That's it.

✅ The YouTube page itself stays normal desktop
✅ No scripts, nothing injected into pages, nothing running in the background
✅ Works with Chrome minimized (e.g. music on while you're gaming)
✅ Only affects youtube.com and googlevideo.com
✅ Collects no data and makes no requests of its own

The whole extension is two small files:

File	What it is
manifest.json	Extension info and permissions
rules.json	The one rule that sets the phone user agent

Read them before installing. There's nothing else.

Install
Download this repo (Code → Download ZIP) and unzip it
Open chrome://extensions in Chrome
Turn on Developer mode (top right)
Click Load unpacked and select the folder that contains manifest.json
Refresh YouTube

Works in Chrome and other Chromium browsers (Edge, Brave, Opera…).

Chrome may show a "Disable developer mode extensions" popup on startup. Just close it. Don't click Disable.
