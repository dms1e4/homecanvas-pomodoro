# homecanvas-pomodoro

A **Pomodoro** widget in Dart for [HomeCanvas](https://github.com/vwillcox/HomeCanvas): a focus timer with short breaks, a long break and tap controls, made for the panel.

![Preview](widgets/pomodoro/screenshot.png)

## What it does

- Focus sessions (25 minutes by default), a short break (5 minutes) and a long break (15 minutes) after every 4 sessions.
- Session lengths and the number of sessions before a long break can be changed in the widget's settings.
- The next phase starts automatically, or waits for a tap, as you prefer.
- A chime when a phase runs out by itself (or no sound, or any sound the app offers, including uploaded MP3s), once per ending and silent while Do Not Disturb is on; any tap on the tile silences it. Skipping a phase makes no sound.
- A ring of time running down, the current phase, one dot per session in the round and three controls: reset, start or pause, skip. Reset and skip are 48×48 touch targets, with a wider start or pause button between them.
- On a tall 2×3 tile the round's dots take a line of their own under the phase.
- It fits the size of its tile and draws with the panel's theme (`w.theme`).
- No network and no external data: it is a local timer, `permissions: []`.

The timer's state lives in memory for the lifetime of the app and catches up when its page comes back (or after the screen has been off); it starts afresh when the panel is restarted.

## Installation

### As a Custom widget (single file)

1. In the HomeCanvas editor open **Custom widgets → ＋ Upload a widget** and choose `widgets/pomodoro/pomodoro.dart`.
2. Wait for the build and the panel restart, then add **Pomodoro** from **Add a widget → Time & day**.

The **Widgets written in Dart** switch must be on in the panel's settings.

### From the catalogue

The widget is in the official catalogue: the first version was merged in pull request [vwillcox/HomeCanvas-Widgets#8](https://github.com/vwillcox/HomeCanvas-Widgets/pull/8). The 1.1.0 changes are proposed in a follow-up pull request; once merged, install it from the editor's **Extensions** page.

## Structure

```
widgets/pomodoro/
  addon.json               add-on descriptor
  pomodoro.dart            widget, timer logic and descriptor
  screenshot.png           preview image generated from the widget preview
  test/pomodoro_test.dart  timer and widget tests
```

## Words and translations

The widget is written in British English. The words on the tile go through `tr()` under the `widget.pomodoro.*` keys, so translation packs can translate them:

| Key | English |
| --- | --- |
| `widget.pomodoro.focus` | Focus |
| `widget.pomodoro.shortBreak` | Short break |
| `widget.pomodoro.longBreak` | Long break |
| `widget.pomodoro.running` | Running |
| `widget.pomodoro.ready` | Ready |
| `widget.pomodoro.paused` | Paused |
| `widget.pomodoro.reset` | Reset |
| `widget.pomodoro.pause` | Pause |
| `widget.pomodoro.start` | Start |
| `widget.pomodoro.skip` | Skip to the next phase |
| `widget.pomodoro.sessionsDone` | Sessions done: {done} of {rounds} |

## Development and tests

You need a checkout of HomeCanvas (`main` branch) and Flutter stable. With this repository next to HomeCanvas:

```bash
# from the root of HomeCanvas
HOMECANVAS_ADDONS="$PWD/../homecanvas-pomodoro/widgets" HOMECANVAS_ADDON_TESTS=1 \
  bash scripts/widget-build.sh generate
flutter pub get
flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings \
  lib/dashboard/widgets/custom/addons/pomodoro test/addons/pomodoro
flutter test --no-pub test/addons/pomodoro/pomodoro_test.dart
```

The 35 tests cover the timer logic (phases, pauses, catching up on elapsed time, settings, finished phases) and the widget (controls, options, layout, sound, handing the tile to another widget id, and touch target sizes).

## Licence

MIT — see [LICENSE](LICENSE).
