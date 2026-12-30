# toxscreen

Finds every bundled copy of Chromium on your Mac and shows how much of each app it is.

![21 blood tubes, each filled with chrome to the share of Chromium in one app](film/still.jpg)

```
blood build toxscreen.main -o target/toxscreen
./target/toxscreen
```

```
  Notion    297 MB   ███████████████████████░   95%   283 MB
  Slack     285 MB   ██████████████████████░░   92%   262 MB
  Figma     293 MB   █████████████████████░░░   89%   262 MB
```

Pass folders to screen something other than `/Applications`. `--json` prints the raw numbers.

## What counts

- An app is positive when a framework inside it carries both `icudtl.dat` and `resources.pak`.
  Electron and CEF apps do. Apps that use the system WebKit do not.
- The Chromium share is the size of that framework divided by the size of the app.
- Real browsers are listed but not counted: they open `https` links and are not built on Electron.
- Sizes are file sizes in decimal units, 1 MB = 1,000,000 bytes, so they can differ from Finder.

macOS only. Needs [Blood](https://github.com/anomalyco/blood) 0.0.23 or newer.

## The film

The video is code too: [film/toxscreen.blood](film/toxscreen.blood), rendered with
[Bloodshot](https://github.com/anomalyco/bloodshot) 0.1.0. The metal in each tube fills the real
share of its volume, and the last drop is this binary at the same scale as Slack.

To render it, copy the file into `src/examples/studies/` of a Bloodshot checkout and run
`BLOODSHOT_SPP=12 BLOODSHOT_DENOISE=oidn ./scripts/bloodshot render toxscreen`. The numbers in it are from one Mac, so yours will differ.

## License

MIT
