# VideoLink

Watch a video together from different machines, with playback kept in sync.

VideoLink is a small self-hosted server for watching a local video file with friends over a network.
Everyone opens the same page in a browser.
When anyone presses play, pauses or seeks, every other viewer's video does the same.
The host picks the video and subtitles from a folder on their own machine; nothing is uploaded to a third party.

![Two browsers playing the same VideoLink session, both paused at 0:43 with the same subtitle](docs/two-viewers-in-sync.png)

*Two separate browser sessions on one VideoLink server.
The left one sought to 0:42 and paused; the right one followed within a few hundredths of a second.
The test video and subtitle line were made for this screenshot.*

## What it does

- **Synchronised playback.** Play, pause and seek in any browser are sent to every connected viewer over a WebSocket.
- **Join a running session.** A viewer who presses play for the first time asks the others for the current time and joins there, instead of restarting the video for everyone.
- **Host-only control of what plays.** The host drops a file onto the page; the server finds a file of that name in its `resources/` folder and switches all viewers to it. Only requests from the host machine itself may change the file.
- **Subtitles.** Drop an `.srt` file the same way; it is converted to WebVTT while it is streamed to the browser, so no converted copy is stored.
- **Streaming.** The video is served with HTTP range requests, so viewers can seek without downloading the whole file.

## Requirements

- [Node.js](https://nodejs.org/) and npm.
- OpenSSL, to make the HTTPS certificate.
- A browser that can play the video's format (MP4 with H.264 is the safe choice).

## Install and run

```sh
git clone https://github.com/HGinnerup/VideoLink.git
cd VideoLink
npm install
npm run setup      # creates resources/ and ssl/, and a self-signed certificate (OpenSSL asks a few questions)
npx tsx app.ts     # starts the server on https://localhost:31845
```

Then:

1. Put a video, and optionally an `.srt` subtitle file, anywhere under `resources/` (a symbolic link to your media folder works too).
2. On the host machine, open <https://localhost:31845> and accept the self-signed certificate warning.
3. Drag the video file from your file manager onto the page; then the `.srt` file if you have one.
4. Viewers open `https://<host's address>:31845`, accept the certificate warning and press play.

Port 31845 is set in `app.ts`; viewers outside the host's network need it forwarded or a VPN.

## How it works

```text
browser (public/sync.js)  ⇄  WebSocket  ⇄  SyncClient ─┐
browser (public/sync.js)  ⇄  WebSocket  ⇄  SyncClient ─┼─ ClientGroup ← SyncManager
browser (public/sync.js)  ⇄  WebSocket  ⇄  SyncClient ─┘
```

- `app.ts` is an Express app on an HTTPS server. It serves the page, `/movie`, `/captions` and `/set-resource`, and hands WebSocket upgrades on the same port to the sync layer.
- `SyncClient` wraps one socket: it parses each JSON message, stamps it with the sender's id and emits it as a typed event.
- `ClientGroup` holds the connected clients. A listener added to the group is attached to every current client and to every client that joins later, and is removed again when a socket closes.
- `SyncManager` decides what is relayed: `play`, `pause`, `seek`, `getTime` and `ping` are broadcast to the group.
- `public/sync.js` applies incoming events to the `<video>` element. Because applying a remote seek or play fires the same browser events as a local one, it ignores local events for 300 ms after a remote one, so viewers don't echo each other's actions in a loop.
- `util/fileUtil.ts` searches `resources/` recursively, with all subfolders searched in parallel, and takes the first match (`Promise.any`).

## Limits

- One shared session per server; everyone connected watches the same video.
- No login: anyone who can reach the port can watch and control playback. Only changing the file is limited to the host.
- The host check accepts only IPv6 loopback (`::1`), so the host must open `https://localhost:31845`, not `https://127.0.0.1:31845`.
- Files are found by name only; if two files under `resources/` share a name, either may be chosen.
- A new subtitle file is picked up when a viewer reloads the page.
- The certificate is self-signed, so every browser shows a warning once.

## Licence

[MIT](LICENSE)
