# OBS Customizable Countdown Timer

[Português (Brasil)](README.pt-BR.md)

A single-file, fully customizable countdown/count-up timer for OBS Studio. It runs as a Browser Source, keeps accurate time across scene changes and page reloads, and does not require a server or dependencies.

## Features

- Countdown or count-up mode
- Hours, minutes and seconds (7 hours by default)
- Custom font, Google Fonts, colors, outline, shadow and background
- Warning color, end color, blinking, end text and optional beep
- Progress bar or circular ring
- Optional label above or below the timer
- State saved in `localStorage`
- Keyboard controls through OBS **Interact**

## Quick start

1. Download `timer.html`.
2. Open it in your browser and use the configuration panel on the right.
3. Set the duration and appearance.
4. Click **Copy** under “URL for OBS”.
5. In OBS, add **Browser Source**, enable **Local file** or paste the generated `file:///...` URL.
6. Use a canvas such as `1000 × 300`, then resize the source as needed.

Seven-hour timer that starts automatically:

```text
file:///C:/path/to/timer.html?h=7&autostart=1&panel=0
```

Seven hours with a progress bar and a yellow warning during the last 10 minutes:

```text
file:///C:/path/to/timer.html?h=7&autostart=1&bar=bar&barWidth=900&warnAt=600&size=200&panel=0
```

## Live controls

Right-click the source in OBS and choose **Interact**:

| Key | Action |
|---|---|
| Space | Start / pause |
| R | Reset |
| Up / Down | Add / subtract 1 minute |
| Left / Right | Add / subtract 10 seconds |
| H | Show / hide the configuration panel |

The timer uses an absolute clock, so reloading the source or switching scenes does not lose elapsed time.

## License

MIT. See [LICENSE](LICENSE).
