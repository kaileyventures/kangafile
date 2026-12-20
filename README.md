<p align="center"><img src="banner.svg" alt="Kangafile" width="720"></p>

# Kangafile

Live: https://kaileyventures.github.io/kangafile/

Send files straight from your browser to the other person. No upload, no account, nothing stored on a server. Like a kangaroo carries its joey, Kangafile carries your files in its pouch, browser to browser.

Pick one file or many, tap Create link, and share the code, link, or QR. The other person opens it, sees the file list, accepts, and the files travel directly between the two browsers. Both of you need the page open at the same time.

## Features

- Multiple files in one go, with names and sizes shown before anything downloads
- Short room code, shareable link, and QR code
- Receiver accepts first, nothing downloads without a yes
- Live progress on both sides, cancel anytime
- Dark and light theme
- One single HTML file, easy to host anywhere

## How it works

Kangafile uses WebRTC through [PeerJS](https://peerjs.com/). A small public broker only introduces the two browsers to each other. After that, file data moves peer to peer and never touches a server. The QR code is drawn locally with [qrcodejs](https://github.com/davidshimjs/qrcodejs).

Want your own broker? Run a [PeerServer](https://github.com/peers/peerjs-server) and open the page with `?broker=your-host:9000`.

## Honest limits

- Both sides must stay online with the page open until the transfer finishes.
- Some strict office or mobile networks block direct connections. If connecting fails, try another network.
- Very large files depend on the receiving browser's memory, since each file is assembled before saving.

## Run it

Open `index.html` in a browser, or host it on any static host such as GitHub Pages or Cloudflare Pages. HTTPS is needed for WebRTC on most browsers, localhost works for testing.

## License

MIT. See [LICENSE](LICENSE).

Developed by [Yallah Habibi](https://yallahhabibi.is-a.dev/)
