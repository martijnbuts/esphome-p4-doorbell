# esphome-p4-doorbell

Live Reolink doorbell video and audio on an ESP32-P4 LVGL display with ESPHome.

**Manual:** [docs/MANUAL.md](docs/MANUAL.md) · [PDF](docs/Manual-P4-doorbell.pdf) · **Performance:** [docs/PERFORMANCE.md](docs/PERFORMANCE.md)

When someone rings, the display opens a page with the live picture of the doorbell at
10 frames per second with under 1 s delay, and plays the doorbell audio on its speaker.
A video button shows the picture without a ring, and an optional **Talk** button sends the
display's microphone to the doorbell's speaker.

![Setup](docs/setup.png)

## What is in here

| Path | What it is |
| --- | --- |
| [`components/jpeg_stream`](components/jpeg_stream) | ESPHome external component: receives an MJPEG stream (or repeated JPEG snapshots) in a background task and decodes every frame onto an LVGL canvas: ESP32-P4 hardware JPEG decoder, or JPEGDEC in software on the ESP32-S3 and other ESP32s. Standalone description and upstream proposal: [components/jpeg_stream/README.md](components/jpeg_stream/README.md) |
| [`components/lvgl_screenshot`](components/lvgl_screenshot) | ESPHome external component: shows the LVGL screen as a camera in Home Assistant, only when Home Assistant asks for a picture. The JPEG is made by `camera_encoder` in a task of its own: software on every ESP32, or the ESP32-P4's JPEG codec. Standalone description: [components/lvgl_screenshot/README.md](components/lvgl_screenshot/README.md) |
| [`components/camera_encoder`](components/camera_encoder) | Copy of ESPHome's `camera_encoder` with `type: hardware` for the ESP32-P4's JPEG codec, until ESPHome has it ([esphome#24762](https://github.com/esphome/esphome/pull/24762), open on 25 December 2026): [components/camera_encoder/README.md](components/camera_encoder/README.md) |
| [`components/go2rtc_talkback`](components/go2rtc_talkback) | ESPHome external component: talk back through a camera; serves the microphone as a WAV and lets go2rtc play it on the camera's two-way audio channel |
| [`example/doorbell.yaml`](example/doorbell.yaml) | Package with the doorbell page, the scripts, the audio and the fallback to Home Assistant snapshots |
| [`example/waveshare-p4-7b.yaml`](example/waveshare-p4-7b.yaml) | Complete device configuration for the Waveshare ESP32-P4-WIFI6-Touch-LCD-7B |
| [`example/go2rtc.yaml`](example/go2rtc.yaml) | Configuration for the go2rtc add-on (MJPEG + AAC from the camera's RTSP stream) |
| [`example/prewarm.yaml`](example/prewarm.yaml) | Optional: start the stream when a presence sensor (e.g. person detection) turns on, so the picture is there at once when someone rings |
| [`example/talkback.yaml`](example/talkback.yaml) | Optional: a **Talk** button on the doorbell page; the display's microphone plays on the doorbell's speaker (built, not yet tested with sound) |
| [`example/measure.yaml`](example/measure.yaml) | Measurement package: main loop time per component, CPU per task, an A/B switch |
| [`docs/`](docs) | The manual as Markdown and PDF, and the setup diagram |

## Quick start

```yaml
external_components:
  - source: github://martijnbuts/esphome-p4-doorbell@main
    components: [jpeg_stream]

jpeg_stream:
  - id: doorbell_stream
    canvas: doorbell_video        # an LVGL canvas widget
    timeout: 10s

# then, for example in an on_click:
#   - jpeg_stream.start:
#       id: doorbell_stream
#       url: "http://user:password@192.168.1.10:1984/api/stream.mjpeg?src=doorbell_mjpeg"
#   - jpeg_stream.stop: doorbell_stream
```

Add `stats_interval: 10s` to log receive, decode, hand-off and LVGL refresh times while the stream runs.

The manual explains the whole setup: go2rtc, the firewall rule, the doorbell page and the audio.

### Screenshot of the display (optional)

```yaml
external_components:
  - source: github://martijnbuts/esphome-p4-doorbell@main
    components: [jpeg_stream, lvgl_screenshot, camera_encoder]

camera_encoder:
  type: hardware          # ESP32-P4 JPEG codec
  quality: 85
  chroma_subsampling: "4:4:4"

lvgl_screenshot:
  name: "Screen"          # becomes camera.<device>_screen in Home Assistant
```

The same works on an ESP32-S3 (or any ESP32) with LVGL: leave out `camera_encoder` in
`external_components` and `type: hardware`; ESPHome's own `camera_encoder` then encodes the picture in
software, in a background task. Without a `camera_encoder:` block it uses the default quality of 80.

Home Assistant then shows the display as a camera. A picture is only made when Home Assistant asks
for one. See [Screenshot of the display](docs/MANUAL.md#optional-screenshot-of-the-display) in the manual.

## Measured

On a Waveshare ESP32-P4-WIFI6-Touch-LCD-7B with a Reolink D340P (sub-stream 640×480), 12 October 2026:

| | Before (`online_image`) | Snapshots via HA | MJPEG via go2rtc |
| --- | --- | --- | --- |
| Frames per second | 0.4 | 3.6 | 10 (the camera's frame rate) |
| Receive + decode per frame | ~2.7 s in the main loop | ~0.25 s, background task | ~7 ms, background task |

The limit is the LVGL refresh of the 640×480 canvas, not the network or the decoder:

| Display firmware | LVGL refresh per frame | Synthetic source shown |
| --- | --- | --- |
| LVGL `rotation: 180`, ESP-IDF 5.5 (October 2026) | ~41 ms | 30 fps in → 21.5 fps |
| No rotation, ESP-IDF 6, LVGL draws the picture with the PPA (as now) | ~21 ms | 30 fps in → 29.9 fps; 60 fps in → 38.8 fps |

With a go2rtc `preload` the first frame is on the screen 0.13 s after the page opens (7.7 s
without). Details, how to measure and ideas to make it faster:
**[docs/PERFORMANCE.md](docs/PERFORMANCE.md)**, which starts with an overview of which hardware
(JPEG codec, PPA, DMA2D) does what and when it is on
([Hardware acceleration at a glance](docs/PERFORMANCE.md#hardware-acceleration-at-a-glance)).
It also covers a known ESP32-P4 risk: the hardware
JPEG decoder and the PPA share the DMA2D controller, which can hang under load
([DMA2D: JPEG decoder and PPA](docs/PERFORMANCE.md#dma2d-jpeg-decoder-and-ppa)).

## Requirements

ESP32-P4 with PSRAM, ESPHome dev with its default ESP-IDF 6.1.1 (LVGL 9.6), Home Assistant with
the go2rtc add-on for the MJPEG stream and the audio. Other ESP32s with PSRAM, such as the S3, also
run `jpeg_stream`: they decode in software, which gave 6–7.5 fps on an ESP32-S3 with an 800×480
panel instead of the camera's 10 fps (see the
[jpeg_stream README](components/jpeg_stream/README.md#measured)). With ESP-IDF 6 LVGL draws with the PPA; see
[Hardware acceleration at a glance](docs/PERFORMANCE.md#hardware-acceleration-at-a-glance).
Older ESPHome releases are not tested with the current code.

Checked on 25 December 2026 with ESPHome 2027.1.0-dev (commit `d09d54a773`) and ESP-IDF 6.1.1:

- all test configurations validate, and the code passes ESPHome's own lint checks;
- the author's ESP32-P4 display was built and updated with this version: `jpeg_stream` shows the doorbell
  stream and `lvgl_screenshot` with the hardware `camera_encoder` makes a picture;
- `go2rtc_talkback` was built into the same firmware, but talking was not tested with this version.

The ESP32-S3 with the software decoder and encoder was last run on 28 November 2026.

## State of the pull requests for ESPHome

On 25 December 2026:

| Component | State |
| --- | --- |
| `camera_encoder` with `type: hardware` | open: [esphome#24762](https://github.com/esphome/esphome/pull/24762), documentation [esphome.io#8574](https://github.com/esphome/esphome.io/pull/8574) |
| `lvgl_screenshot` | not submitted |
| `jpeg_stream` (the doorbell video) | not submitted; the open questions are in its [README](components/jpeg_stream/README.md) |
| `go2rtc_talkback` | not submitted |

## Credits

The hardware JPEG decoding follows the approach of the transcoder and picture_viewer
components in [p1ngb4ck/esphome](https://github.com/p1ngb4ck/esphome).

## License

[MIT](LICENSE)
