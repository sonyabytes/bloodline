<div align="center">

<img src="icon.svg" alt="" width="128">

# bloodline

**Phone calls for [Blood](https://github.com/anomalyco/blood): who's ringing, who picked up, and who hung up first.**

<a href="https://github.com/sonyabytes/bloodline/raw/media/bloodline-film.mp4"><img src="https://raw.githubusercontent.com/sonyabytes/bloodline/media/bloodline-film.webp" alt="A short film: a white phone rings, blood runs down its cord to a black phone, Ada and Bob talk until the cord snaps, and then the call reconnects." width="720"></a>

<sub><a href="https://github.com/sonyabytes/bloodline/raw/media/bloodline-film.mp4">Download it with sound</a> (9 MB)</sub>

</div>

WebRTC moves the sound, but it has no idea what a phone call is. Bloodline is that missing part: ringing, answering, declining, busy, no answer, reconnecting and hanging up.

You tell it what happened, and it tells you what to do next. It does no I/O of its own, so it works with any signaling channel and any WebRTC engine, including the one in a browser.

> [!WARNING]
> Bloodline has no WebRTC engine of its own yet, so something else has to carry the sound. The browser example uses the browser's. Blood itself is early pre-alpha, so expect both to change.

## Try it

You need [Blood](https://github.com/anomalyco/blood#get-started). Run these from the root of this repository:

| Command | What it does |
| --- | --- |
| `blood run examples.browser.main` | A real call between two browser tabs. Open [/ada](http://localhost:8080/ada) and [/bob](http://localhost:8080/bob), and wear headphones or it will echo. |
| `blood run examples.first_call.main` | Prints every step of one call, with no network or sound. |
| `blood run examples.ringback.main` | Writes `ringback.wav`, the tone you hear while the other phone rings. |

The code is in [`examples/`](examples).

### If it won't connect

Some privacy browsers hide your network address from web pages, and WebRTC can't connect without one. The page tells you when that's happening. In Helium, open `helium://flags/#webrtc-ip-handling-policy`, choose **Default public and private interfaces** and relaunch. That applies to every site, so switch it back when you're done, or use Chrome for this instead.

## Use it

```sh
blood pkg add github:sonyabytes/bloodline@v0.1.0
```

A `Line` is one person's phone. Everything you do to it returns a list of effects for your app to carry out, in order:

```blood
let ada = bloodline.Line.new("ada", bloodline.Config {})

for effect in ada.dial("bob", call_id, now)? {
    match effect {
        .Send { to, signal } => send(to, signal.encode()),
        .Ring { from } => start_ringing(from),
        .StopRing => stop_ringing(),
        .StartMedia { offer } => open_microphone(offer),
        .RemoteMedia(media) => give_to_engine(media),
        .RestartMedia => make_new_offer(),
        .StopMedia => close_microphone(),
        .Ended { peer, why } => show_ending(peer, why.name()),
    }
}
```

`now` is in milliseconds, from any clock that doesn't go backwards.

| When this happens | Call |
| --- | --- |
| Someone presses a button | `dial`, `accept`, `decline`, `hang_up` |
| A signal arrives | `receive(from, Signal.decode(text)?, now)` |
| Your WebRTC engine has an offer, answer or candidate to send | `local_media` |
| Your WebRTC engine connects, or loses its connection | `media_up`, `media_down` |
| The time in `deadline()` arrives | `tick` |

Your signaling channel has three jobs:

1. **Deliver signals in order.**
2. **Say who really sent each one.** Pass `receive` the name your server signed in, never one from the message.
3. **Give each call a new id that's hard to guess**, such as 128 random bits in hex.

### Good to know

- **Calling each other at the same moment connects you.** Both phones settle on the same call without asking anyone.
- **The microphone waits for a yes.** `StartMedia` only comes after this person dialed or picked up.
- **Nothing rings forever.** By default a call rings for 30 seconds, has 15 seconds to connect, and has 20 seconds to come back after a drop. Change these in `Config`.
- **Strangers can't touch a call.** Signals from anyone who isn't on it are ignored, and a new caller hears busy.
- **One call per line.** There's no call waiting, hold or group calls.

### G.711

`bloodline.g711` encodes and decodes the telephone codec, mu-law and A-law. Every WebRTC browser has to support it, so you can send sound to one without Opus.

```blood
let packet = bloodline.g711.ulaw_encode(samples)
let samples = bloodline.g711.ulaw_decode(packet)
```

## How it's tested

`blood test` includes a [model](model_tests.blood) that runs two real `Line`s through every order that up to three calls between them can happen in. It checks that:

- when every message arrives, both phones agree about the call once things go quiet
- when messages get lost, nobody rings forever or sits on a call alone
- no microphone opens before its owner said yes

It also breaks the logic on purpose, to prove the model would notice.

## License

[MIT](LICENSE)
