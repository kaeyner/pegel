# Pegel – mixer for Windows

[🇩🇪 Deutsch](README.md) · **🇬🇧 English** · [🇹🇷 Türkçe](README.tr.md)

With Pegel you control game, browser, music and Discord **separately for yourself**. Anyone watching your **Discord stream** still hears game and apps **at full volume**. On top of that you get a microphone with pro effects, a headphone equalizer and control of BEACN devices without the BEACN app.

**Download:** [Pegel.zip (latest version)](https://github.com/kaeyner/pegel/releases/latest/download/Pegel.zip) · [All versions](https://github.com/kaeyner/pegel/releases)

---

## Contents
1. [Install and start](#1-install-and-start)
2. [The setup check](#2-the-setup-check)
3. [How Pegel works](#3-how-pegel-works)
4. [The pages at a glance](#4-the-pages-at-a-glance)
5. [Setting up Discord](#5-setting-up-discord)
6. [Setting up Windows](#6-setting-up-windows)
7. [Recording clips](#7-recording-clips)
8. [BEACN Mic and Mix Create](#8-beacn-mic-and-mix-create)
9. [Updates](#9-updates)
10. [If something doesn't work](#10-if-something-doesnt-work)
11. [Quitting or removing Pegel](#11-quitting-or-removing-pegel)
12. [For tinkerers: build it yourself](#12-for-tinkerers-build-it-yourself)

---

## 1. Install and start

1. Download **Pegel.zip** (link above).
2. Right-click the zip → **“Extract All”**. Put the folder in a permanent place, for example `Documents\Pegel`. Don't leave it in your Downloads folder if you clean that up often.
3. In the folder, double-click **“Pegel starten”** (that's “Start Pegel”).
   - If Windows says “Windows protected your PC”: click **“More info”** → **“Run anyway”**. Pegel is digitally signed (“Pegel”), but not yet registered as known with Microsoft, so Windows asks the first time.
4. Pegel opens in its own window and starts with the **setup check**.

**Language:** Pegel uses the language of Windows automatically (German, English or Turkish; any other language gets English). You can change it anytime under **Settings → Appearance → Language**.

**Requirement:** Windows 11 or an up-to-date Windows 10. Nothing else needs to be installed.

Pegel then runs at the bottom right next to the clock (taskbar icon). Clicking it opens the window. If you close the window, Pegel keeps running lightly in the background.

---

## 2. The setup check

The setup check is a checklist that walks you **step by step** through everything needed for perfect sound. You'll find it in the menu on the left under **“Setup check”** and in the settings.

- On the very first start Pegel opens it by itself.
- Whatever Pegel can check itself (for example whether Discord uses the right microphone) gets **ticked off automatically**.
- You tick off the rest with **“Done”**. Optional items can be dismissed with **“I don't need this”**.
- The next open step has a blue outline. **“Next step”** jumps straight to it.
- **“Start over”** reopens all items you ticked off yourself.

The items adapt to your PC. With a BEACN Mic, for example, it's about the mic instead of virtual cables.

| Step | What it's about |
|---|---|
| How Pegel works | What the “Me” and “Stream” bars mean |
| Set up stream protection | So the stream is always at full volume (see [3](#3-how-pegel-works)) |
| Correct listening device | What you're listening through |
| Windows default devices | Headphones and microphone as defaults in Windows |
| Let Pegel take over BEACN | Only with BEACN devices |
| Set up microphone automatically | Pegel measures your microphone and sets it up |
| Microphone at 100 % in Windows | With one click |
| Discord uses the right microphone | Pegel checks this live as soon as you're in a voice channel |
| Discord settings | See [5](#5-setting-up-discord) |
| Windows doesn't play back your microphone itself | Otherwise your voice ends up in the stream |
| Windows doesn't lower anything | See [6](#6-setting-up-windows) |
| Start Pegel with Windows | So stream protection runs after every restart |
| Shortcuts, clips, streaming, channels, profiles | The fine details |

---

## 3. How Pegel works

### Two volumes: “Me” and “Stream”
In the **mixer** every channel (Game, Browser, Music …) has two bars:

- **Me**: how loud **you** hear something. You set this one.
- **Stream**: how loud the viewers of your **Discord stream** hear it. Normally this fader is fixed at 100 % (lock icon). If something is too loud in the stream, for example the music, tap the **lock above the fader**. Then you can turn the channel down **in the stream only** (down to 10 %), while you hear it unchanged. Tap the lock again to lock the fader, the value stays. When something is turned down, the number shows in orange and the top of the mixer tells you which channels. Double-click the unlocked fader to go back to 100 %.

So you can turn the game down to understand your friends well, and it's still easy to hear in the stream.

### Stream protection (the technology behind it, briefly)
Pegel puts your apps on a device you don't use (the **“silent device”**, for example your monitor's audio) and mutes it. Discord records them there at full volume. At the same time Pegel plays everything to you in **your** volume on your headphones, in a way that it doesn't end up in the stream a second time.

- Pegel usually finds a free device by itself: the audio of a monitor or TV (HDMI/DisplayPort), a digital output or the mainboard's speaker jack.
- If there is none (for example because you only listen through a headset on the BEACN Mic), the free [VB-CABLE](https://vb-audio.com/Cable/) helps. Pegel then offers the button **“Install VB-CABLE”** in the setup: it downloads the official package, Windows asks for permission once, then it continues by itself. If the device does not show up, restart the PC. With **“Continue without stream protection”** you can also skip this step, then the stream hears everything as loud as you do.
- **VB-CABLE is only needed if there is no free device.** If you listen through the jack on the mainboard and have a monitor with audio, you don't need it. Since 2.35.0 the setup still always offers VB-CABLE (“Prefer a separate, invisible device?”), for example to keep your monitor's audio free or for **7.1 surround sound**. Afterwards “CABLE Input” is already selected as the silent device.
- Apps that were already running when you turned on stream protection may need to be **restarted once**. Pegel tells you which ones.

### What is never rerouted
Discord (except with “Discord at full volume in clips”, see [7](#7-recording-clips)), OBS, Voicemeeter, TeamSpeak, Wave Link, SteelSeries Sonar and the BEACN app. Pegel only listens to these apps but doesn't change them.

---

## 4. The pages at a glance

### Mixer
- One strip per channel, plus **Output** (your overall volume) and **Microphone**.
- **Drag apps into channels:** drag the app icon at the bottom of a strip into another channel with the mouse. Pegel sorts new apps in by itself (Discord → Chat, browser → Browser, Spotify → Music …). An app only shows up once it has played sound. Until then a channel says “Drag an app here”.
- **Discord sounds (from 2.25.0):** Discord plays join, leave and message sounds from a separate process. Pegel therefore shows them as their own app **“Discord-Töne”** (Discord sounds). If they are in the chat channel, the chat gets a second bar **“Sounds”** (bell), from 2.25.1 always, even before the first sound played: it makes the sounds quieter or louder without changing the voices. The “Me” bar controls both together. Discord itself has no slider for this, only on/off under Settings → Notifications → Sounds.
- Below each fader there's room for two apps. If a channel has more, you can scroll in that field. That way all faders stay the same height.
- **Many channels:** if not all channels fit next to the sidebar, it only shows icons (name on hover). If there's still not enough room, the channels are exactly wide enough that only whole channels are visible. You reach the rest by swiping or scrolling sideways, snapping channel by channel.
- **“+”** creates a new channel, **“…”** renames it, gives it a color (including any custom color via the colorful field) and an icon, or deletes it.
- **Large screens:** in fullscreen (from about 1900 × 1000 pixels) the faders use the full width. Below them status tiles appear: Discord stream (protected apps), **Status** (since 2.40: the status light from the settings as a tile with a green, orange or red dot, the most important hint and a bar showing how far the setup is; a click opens the settings), **Playing now** (the three loudest apps with level), Microphone (speaking, muted, compressor), **Distance** (since 2.41, only when “Compensate distance automatically” is on in the microphone page: Near, Medium or Far with the colour bar from green to red and how much Pegel is boosting you right now; a click opens the microphone page. In normal fullscreen the clock makes room for it, from about 2300 pixels wide it stays), Playback (device, volume, whether the sound runs stable) as well as time, date and active profile. With **effects** turned on, the tiles glow brighter in their color when something happens. When you speak and for the loudest apps it glitters, and a green dot breathes while the stream hears everything. The tiles also appear in smaller windows (from about 880 pixels high, e.g. half a screen), a bit smaller, and the faders get shorter for them. In low windows and on wide, flat screens (e.g. a touch bar) they stay hidden so the faders have enough room.
- The **level meter** next to each fader rises quickly and falls gently. A small line briefly shows the last peak, red means it was very loud.
- **On/Muted** at the bottom of the strip. Muted only applies to you, the stream keeps hearing it.
- Top right: switch the **profile** and the state of stream protection.
- On the microphone: **“Stream on/off”**. Whether your voice should also be heard in the Discord stream (default: off, because people hear you in the voice channel anyway).

### Apps
Every app individually: its own fader (in addition to its channel), mute, choose a channel, and with the shield icon turn stream protection on or off just for this app. Below it says what's happening with the app right now, for example “Stream hears it at full volume” or “Please restart this app once”.

The Windows **system sounds** (notifications, error sounds) also show up as their own “app” and can be turned down or muted that way. There's no stream protection for them, only the volume for you.

### Microphone
**Without a BEACN Mic** Pegel processes your voice itself:
- **Set up automatically:** Pegel listens for about 10 seconds (stay quiet, soft hiss in your headphones, then speak) and sets gain, noise gate, compressor, echo protection, tone and background filter to match.
- **Sound:** Natural, Clear, Bassy, Warm, Podcast or Studio (warm and rich, inspired by a Shure SM7B).
- **Microphone effects:** so Discord gets the processed voice, Pegel sends it to a virtual cable (e.g. VB-CABLE). In Discord you then choose “CABLE Output” as the microphone. Without a cable Discord hears your microphone unprocessed, which works too.
- **Microphone channel:** for sound cards where the microphone only arrives on the left or right.
- **Remove background noise** (Off, Light, Medium, Strong, Maximum): since 2.30 an AI works here (RNNoise, the same one built into OBS). It recognizes your voice and filters out everything else. A first stage removes steady noise (fans, hum, air conditioning). From **“Strong”** on, keyboard and mouse disappear too, and in speech pauses a gate closes that only opens when your voice is detected. **“Maximum”** is as strong as Krisp: only your voice gets through, and quieter voices further away in the room stay out once Pegel has heard your voice for a few seconds. Delay about 40 ms. If you use this, turn off Krisp in Discord. Keyboard or other voices exactly while you speak can't be removed completely even by the AI, but they get much quieter. Since 2.33 your voice sounds more natural with it: the gate looks 20 ms ahead (quiet word beginnings like “s”, “f” or “h” stay on), stays open longer on hissing sounds and word endings and then closes softly instead of abruptly. The first stage now filters only at “medium”, so nothing gets filtered twice. In testing, “Maximum” cut off only a third as many spots as before, and the pauses still stay silent. At the very end there is always a limiter, so your voice never clips or suddenly gets too loud.
- **Noise gate**, **compressor**, **volume leveling**, **tame S sounds**, **bass**, **clarity**, **tone** (equalizer).
- **Volume leveling** keeps your voice at an even volume, even when you move closer to the mic or lean back. It adjusts slowly over seconds (unlike the compressor, which smooths short peaks). On by default. If friends say “sometimes louder, sometimes quieter”, this is the right control.
- **Monitoring:** your own voice quietly in your headphones.
- **Echo protection:** when others talk, Pegel only lets your voice through, not their sound from your headphones.

**With a BEACN Mic** the page shows a glowing **“BEACN Mic detected”** card at the top, and everything is set directly in the mic, including the light. See [8](#8-beacn-mic-and-mix-create).

**Background noise with a BEACN Mic:** right below “Your voice” you choose how strongly to filter. Since 2.48 **Light**, **Medium** and **Strong** are also filtered by Pegel's AI as soon as Discord runs via “Voice Chat Mic” (see below): Light is gentle, Medium makes keyboard and mouse much quieter, Strong adds a gate that only opens the mic when you speak. The filter inside the mic only removes steady noise (fans, hum), it doesn't help against typing and clicks. Without this route Pegel sets Light, Medium and Strong directly in the mic as before (noise suppression 35, 65 or 100 %). If people still hear too much from you, choose **“Maximum (AI)”**: Pegel then records your BEACN Mic, filters it with the same AI as above and passes your voice to Discord via **VB-CABLE**. If VB-CABLE is missing, Pegel installs it at the push of a button, and “Maximum (AI)” then turns on by itself. In Discord you choose **“CABLE Output”** once as the input device, the card shows whether that's right. You no longer need Krisp in Discord. If you later choose Light, Medium or Strong again, Pegel restores everything and Discord goes back to “Microphone (BEACN Mic)”. If your VB-CABLE is already used as the silent device for stream protection, you need a second virtual cable (e.g. “VB-CABLE A+B”). **With a BEACN Mix Create you don't need VB-CABLE at all:** the Mix Create has a built-in route. Pegel sends the filtered voice to “Mic Relay”, and in Discord you choose **“Voice Chat Mic (BEACN Mix Create)”** as the input device. Because the Mix Create makes the voice about 14 dB quieter on this route, Pegel raises it beforehand, with a limiter against clipping. Since 2.33 Pegel measures by itself how much quieter the route really is (it compares what it plays with what arrives in “Voice Chat Mic” while Discord is listening) and compensates exactly that, slowly and without jumps. So the voice sounds neither too quiet nor squashed, also with a BEACN Mic without a Mix Create. **A BEACN Mic on its own (without a Mix Create) has this route too:** in Discord you then choose **“Voice Chat Mic (BEACN Mic)”**. If nothing arrives there, tap “Use VB-CABLE instead” in the card. **Discord permanently via “Voice Chat Mic”:** if this built-in route exists, Pegel always passes your voice on to it, also at Off, Light, Medium and Strong (then without its own effects, the mic does the sound). So you set Discord to “Voice Chat Mic” only once and never have to switch again for “Maximum (AI)”. Calibration, sound, distance compensation and “Room open” keep working directly in the mic. Pegel needs to be running for this. The switch at the bottom of the “Remove background noise” card turns it off, then Discord goes back to “Microphone (BEACN Mic)”.

**Room open** (with and without a BEACN Mic): for evenings when several people are in the room with you and everyone should be heard. One click (or the keyboard shortcut, default Ctrl+Alt+F11) turns off the noise gate and noise suppression, raises the gain a little and lets the compressor kick in earlier, so voices farther away come through well too. Without a BEACN Mic the volume leveler also raises by up to 18 dB. The card then glows orange. A second click restores exactly your previous settings. The shortcut also works when the Pegel window is closed.

**Compensate distance automatically** (with and without a BEACN Mic): if you lean back or turn away, your voice comes through quieter. With the switch on, Pegel keeps comparing how loud you come through while you speak with how you sound close to the mic (Pegel learns that by itself in the first few seconds, just speak normally at your usual distance). If you come through quieter, Pegel slowly raises your voice by up to 8 dB, with a BEACN Mic directly in the mic (gain, and the noise gate opens a little earlier). When you come closer again, everything goes back, since 2.33 already after about 0.3 seconds of speaking and quickly (instead of waiting for the end of the sentence), so you never suddenly get too loud. The live display shows **Close**, **Medium** or **Far** and how much is being raised right now. Only your voice counts: clicks, typing, mouse movements or a creaking chair are filtered out, and Pegel only treats you as “further away” once several sentences in a row come through quieter. Good to know: Pegel only hears the volume. So speaking more quietly is also partly compensated, and with more distance you always hear more of the room. Without a BEACN Mic it only works when the microphone effects are on. It pauses during “Room open” and while calibrating. Whatever you change on the gain yourself becomes the new baseline. After calibrating or changing the sound, Pegel relearns your close distance, so just speak normally for a moment. “Close” means your typical volume, not a single laugh or shout.

**Working together with “Maximum (AI)”:** the AI gate only lets your own voice through and follows your normal volume of the last few seconds. It relearns after calibrating, changing the sound or turning it on. If clear speech is blocked for longer than 1.5 seconds only because of its volume, it would rather open than cut you off. If you still get cut off now and then: in Discord turn off Krisp and its own noise suppression, and for input sensitivity turn “Automatically determine” off with the slider all the way to the left (see the Discord table). Otherwise two programs filter one after the other and Discord cuts off quiet syllables itself. If it stays choppy even though Pegel's microphone meter moves steadily, it's usually the internet connection.

### Headphones
- A glowing card at the top shows what you're listening on and which sound is on. It glows and sparkles with the music in the color of the sound.
- **Presets:** Neutral, More bass, Bass boost, Hear footsteps, Clear voices, Music, Movies and shows, Movies: clear voices, Warm, Brilliant, Softer highs and Quiet in the evening. Each tile shows its curve.
- **Movie mode** (Off, Light, Medium, Strong, Maximum) is meant for movies and shows. Voices get louder and clearer, loud explosions and music quieter, whispers louder, so you don't have to keep reaching for the volume. It affects everything you hear through Pegel, but not the stream, and also works with the equalizer off. With 5.1/7.1 it lifts the center channel, with stereo the middle. Music and effects from the sides, the bass channel and low tones (explosions) are also turned down, more with each level. If music or action is still too loud, pick “Maximum”. If it is off, the preset “Movies: clear voices” sets it to Medium.
  - **Automatically for movies** (from 2.38.0): Movie mode turns on by itself as soon as a video app (VLC, MPC, PotPlayer, Netflix app, Movies & TV …) plays sound or a full-screen browser plays sound (Netflix, YouTube, Disney+ in the browser). It turns off again 5 seconds after it ends. You choose the strength for it below. A level picked by hand above takes priority.
  - **Compare** (from 2.38.0): While you hold “Hold”, you hear everything completely unprocessed, i.e. without movie mode, equalizer, correction, space and “equal loudness”. Let go, and everything is back on.
- **Equal loudness** (from 2.38.0):
  - *All apps equally loud:* YouTube, game, Spotify and co. arrive at a similar volume. Quiet apps get gently louder (up to +9 dB), loud ones quieter. Your sliders still work, silence is not raised. Just for you, the stream stays unchanged.
  - *Friends in Discord equally loud:* Pegel evens out quiet and loud voices in Discord (up to +12 dB). For this, Discord has to run through Pegel, i.e. **“Discord at full volume in clips”** has to be on (the “Turn on” button is right next to it).
- **Correction for your headphones** (from 2.38.0): Every headphone sounds different. [autoeq.app](https://autoeq.app) has measured corrections for thousands of models. Choose your headphones, pick “EqualizerAPO ParametricEq” as the equalizer app, copy the text with “Preamp” and “Filter 1 …”, paste it into Pegel and click “Apply”. Pegel lowers the volume by the preamp value first so nothing clips. Switch it on and off with the toggle, “Remove” deletes it. The correction works on top of the equalizer.
- **Natural space** (from 2.38.0, Off, Light, Medium, Strong): On headphones, music often sounds “inside your head”. With this, each ear hears a little of the other, like with speakers. More relaxed for long listening, best for music and old stereo recordings.
- **My presets:** Save the current sound with a name and color, e.g. "Valorant". The same name overwrites, the × deletes.
- **Equalizer** for everything that runs through Pegel, either as **bars** (one glowing fader per band, sparkles with the music) or as a **curve** (drag points, mouse wheel for sharpness). Below, type in values, add or remove points. Double-click a bar to set it to 0 dB.
- **Hold: hear before** turns off all processing briefly (like “Compare”) so you can hear the difference.
- When Pegel controls your BEACN devices, **listening device A/B** and (with a BEACN Mic) the **headphones on the BEACN Mic** are further down.
- **Extra loud:** up to eight times louder if everything is too quiet for you even with full faders. A limiter prevents crackling. Only for you, the stream stays the same.

### Mix Create
Only appears when a BEACN Mix Create is connected. At the top a **“Mix Create detected”** card (connection, firmware, design), below it the display, knob colors, and knobs and buttons. See [8](#8-beacn-mic-and-mix-create).

### Profiles
Save your setup, for example as “Gaming” or “Stream”. A profile can **load automatically** as soon as a certain game runs, and afterwards your previous one comes back. With a keyboard shortcut you cycle through them in order. Since 2.49 you mark favorite profiles with the **heart** (it fills up like a liquid), they appear at the top of the profile list in the mixer. To **delete**, press and hold the button until it has filled red. A short click deletes nothing.

### Settings
The settings are split into four tabs. Pegel remembers which one you had open last.
- **Search (since 2.49):** Tap the magnifier to the right of the tabs (or Ctrl+F), it expands into a search field. Pegel then searches all four tabs at once and shows only matching settings, for example for 
- **Status light (since 2.35.0):** At the very top of the settings (since 2.35.1, before in the mixer) you see at a glance whether everything is running. **Green** means: stream protection on, apps protected, nothing in the way. **Orange** means: it runs, but something still needs attention, for example an app that has to be restarted, Windows turning games down as soon as Discord runs, or the wrong Windows default device. **Red** means: something is not working right now, for example an audio error or a missing listening device. Every item comes with the right button. It also shows how many setup steps are done (“Continue setup” jumps to the setup check). If a protected app is below 90 % in Pegel, the status light tells you too, with “Set to 100 %” or “It's fine”.
- **Sound:**
  - *Stream protection:* turn stream protection on, off or change it. **Game in stream and clips:** how loud game and apps are in the stream and in clips, nothing changes for you. **Discord at full volume in clips:** see [7](#7-recording-clips). **Clips with NVIDIA** (since 2.36.0): see [7](#7-recording-clips).
  - *Playback:* **What are you listening through?**, **Additional outputs (at the same time)** and **Extra loud**. With additional outputs you play the same sound on several devices at once, e.g. speakers on the PC and a subwoofer on the monitor. Each device can be turned on and off individually. This runs through Pegel's mix, so only with stream protection turned on.
  - *If there are problems:* **Extra stable** against crackling on weaker PCs. **Restart audio** (from 2.38.0) restarts only the audio part when the sound is stuck or gone; also available by right-clicking the Pegel icon next to the clock. Pegel also does this by itself: if an audio part hangs for 5 seconds or the device stops accepting sound for 3 seconds (e.g. after waking from sleep), Pegel restarts it and briefly shows “Audio got stuck and was restarted”. **Report a problem** puts a zip file “Pegel-Bericht” on your desktop (version, Windows, devices, apps, settings and Pegel’s latest messages, no passwords). You can send it to someone when something doesn’t work.
- **In game:**
  - *Keyboard shortcuts:* microphone mute/on (default Ctrl+Alt+F9) next profile (Ctrl+Alt+F10) and room open (Ctrl+Alt+F11). They work even in the middle of a game.
  - *Automatically quieter:* game and music get quieter for you as soon as someone speaks in Discord. You set how much quieter.
  - *On-screen display:* “Microphone muted” at the top of the screen.
- **Appearance:** **Language** (Automatic, Deutsch, English, Türkçe; “Automatic” uses the language of Windows, also for the menu on the Pegel icon, the in-game notices and the Mix Create display), light/dark, style (Glass, Plain, Gamer, Contrast), color (many shades, including lavender, purple, lilac, magenta, fuchsia, rose pink and raspberry, plus gradients like Galaxy, Cotton candy, Aurora, Sunset and Ocean), **sidebar** (Colorful: every page has its own colored tile that sparkles with effects, when switching pages, on hover and with the sound; Accent color: all tiles in your color; Plain: icons only), background (now also Lavender, Galaxy, Cotton candy and Neon; in dark mode **Black (OLED)** is true black without a gray haze), **effects** (faders glow while sound is playing and spray glitter dust, the louder the more; buttons give way when tapped; since 2.49 also: switches squash when toggled, the tab pill glides to the chosen tab, important buttons lean slightly toward the mouse, windows open out of the button you tapped, buttons for longer actions like “Create report” fill up as progress and then show a check mark, at startup a shimmering placeholder appears until everything has loaded, and a dragged slider card in the Mix Create preview tilts with the movement) light display (saves graphics power, also turns off the effects) and **game mode** (default: on): while a game is running, also in borderless fullscreen, or an app in the channel with the game icon plays sound, Pegel switches the open window to power saving by itself (like light display, meters at 30 instead of 60 frames per second). Afterwards everything is back as before. In general Pegel draws the window at most 60 times per second, also on fast screens with 144 or 320 Hz. If the window is minimized or completely covered, it pauses entirely after 3 seconds and Pegel stops calculating the meters. With the background “None” the blur behind the sidebar and cards is dropped, because you can't see it there.
- **App:** updates (version, check for updates, what's new), setup check, start with Windows, desktop shortcut, **Trust Pegel** and quit Pegel.
- **Sound card** is its own tab on the left. It appears as soon as Pegel detects a real sound card (built-in or external, not virtual cables, BEACN devices or sound over HDMI). At the top you see the active playback device with live level, sample rate/bit/channels as tiles, volume as well as exclusive mode and audio enhancements. Below, every detected sound card is shown as its own tile with connection type (USB, PCIe, HD Audio …), manufacturer, driver version with date and status. To change anything, a button leads straight into the Windows sound settings. This is safe, nothing is changed in the background.
- **Trust Pegel** (under App): with “Trust Pegel” you register Pegel's signature as trusted on your PC once. Windows asks for confirmation itself, confirm with “Yes”. This helps against false alarms from your antivirus. If it's already done, there's a checkmark.

### Extras (from 2.50, all off until you turn them on)
Nothing changes by itself after the update. You turn each of these on individually:
- **Soundboard** (Settings → In game): play MP3, WAV or OGG files (30 seconds max) with a click or shortcut, **for you**, **for Discord** or **both**. A **Sounds** page then appears on the left. For Discord to hear them, choose the device Discord uses as its microphone (e.g. “CABLE Input”) under “Sounds for Discord via”. “Automatic” uses the path of the microphone effects. Press again to stop a sound.
- **Push-to-talk / cough key** (Settings → In game): with push-to-talk your microphone is only on while you hold the key. With the cough key it is muted while you hold it. A single key is enough, even Space, Caps Lock or a mouse side button. The game still gets the key.
- **Night mode** (Settings → Sound): between two times (default 11 pm–7 am) everything you hear gets gently quieter (default 6 dB). “Even volume at night” evens out loud and quiet programs and Discord voices. The Discord stream stays at full volume.
- **Hearing protection** (Settings → Sound): a limiter catches sudden loud moments before they reach your headphones (adjustable limit). Pegel also roughly counts how long you listened today and how much of it was loud.
- **What was loud?** (Settings → Sound): a timeline of the last 15 minutes shows when each program made sound. Kept in memory only.
- **Remote control** (Settings → App): control Pegel via web addresses, for example with a Stream Deck plugin that calls addresses (“API Ninja”, “Web Requests”, method GET), or from your phone. The addresses contain a secret key; “Generate new” invalidates old addresses. Default: only from this PC. With “From the phone too (on Wi-Fi)” you open the shown address in your phone's browser and get a remote with mic mute, open room, sounds, profiles and channel sliders (Windows asks once about the firewall: allow “Private networks”). Commands: `mute`, `mikro-an`, `mikro-aus`, `naechstes-profil`, `raum`, `stille`, `sound/<id>`, `profil/<name or number>`, `kanal/<channel>/plus|minus|stumm|0–100`.
- **Mic test** (Microphone page, always there): records 5 seconds the way Discord hears you and plays them back.
- **Pegel's resource use** (Settings → App): shows how much CPU and memory Pegel is using right now. Optionally Pegel warns at the top of the screen if it uses unusually much for a while (at most every 30 minutes).
- **Sound check and copy report** (from 2.51, display only, changes nothing): The traffic light shows your playback device format (e.g. 48,000 Hz, 24 bit) and warns if it is too low. If Pegel measures that clips are too quiet on average, the traffic light suggests "Make louder" (raises **Extra loud**) or "Fine as is". Under Settings → Sound → Troubleshooting, **Check → Copy** copies a ready-made text (version, Windows, format, stream protection, recording apps, level) you can send to a friend who needs help.

---

## 5. Setting up Discord

In Discord click the **gear** at the bottom left → **Voice & Video**:

| Setting | Value | Why |
|---|---|---|
| Input device | With BEACN Mic: **“Microphone (BEACN Mic)”**. With Pegel's effects: **“CABLE Output”**. Otherwise your microphone. **Not** “Voice Chat Mic (BEACN Mix Create)” or “Default” | “Voice Chat Mic” is a **mix including game/system sound** – then the others hear “everything of yours”. Pegel checks this live and warns you |
| Output device | **“Default”** | So you hear Discord through your headphones and Pegel can keep it at full volume for clips |
| Input sensitivity | “Automatically determine” **off**, slider **all the way to the left** | The noise gate decides when you can be heard |
| Noise suppression | **“None”** | Filtered twice, the voice sounds tinny |
| Echo cancellation | **on** | Extra protection against echo |
| Automatic gain control | **off** | Otherwise Discord changes your volume |
| Attenuation | **0 %** | Otherwise Discord also lowers game and music **in the stream** as soon as someone speaks. For you, Pegel's “Automatically quieter” takes care of that |

**Streaming:** in the voice channel click **“Share your screen”** and choose the **game as the application**. The game sound goes into the stream at full volume. Viewers hear your voice and your friends' voices through the voice channel, not twice.

**Volume of individual friends:** right-click the person → User Volume (up to 200 %).

---

## 6. Setting up Windows

Everything is in **Windows Sound**. The setup check has a button for it, or: Windows key, type “Sound” → “Sound settings” → “More sound settings”.

- **Playback:** right-click your headphones → **“Set as Default Device”**.
- **Recording:** your microphone as the default device. With BEACN: “Microphone (BEACN Mic)”, not “Voice Chat Mic”. Pegel now detects such intermediate devices itself.
- **Recording → Microphone → Properties → Listen:** “Listen to this device” must be **off**. Otherwise Windows plays back your voice itself and it ends up in the stream. Pegel detects this and turns it off with one click.
- **Recording → Microphone → Properties → Levels:** **100 %**. Pegel has a button for this.
- **Communications:** **“Do nothing”**. Otherwise Windows lowers all other apps as soon as Discord is running. Since 2.24.1, Pegel itself no longer triggers this lowering (before, it could make Discord's join sounds quiet or silent). Since 2.35.0, Pegel detects this setting itself and changes it with the **“Turn off”** button (in the status light and the setup check).

---

## 7. Recording clips

Clip apps record in two ways. Depending on which, you set something different in Pegel.

**App by app** (Discord Clips, Medal, Steam, Outplayed):
- They record every app at the volume Windows gives it. Thanks to stream protection, game and music are at full volume there.
- Turn on **“Discord at full volume in clips”** (Settings → Sound). Then clips always get your friends' voices at full volume, while you keep hearing them at your volume. For this, Discord's output device must be set to **“Default”**.
- If the game is too loud compared to the voices in the clip: turn down **“Game in stream and clips”**, for example to 50 %. Nothing changes for you, and Discord stays at full volume.
- **Discord Clips:** Discord → Settings → Clips: turn on and remember the shortcut.

**Everything you hear** (NVIDIA, AMD, Xbox Game Bar):
- These apps record your headphone sound, so exactly your mix.
- Set the volumes in Pegel the way the clip should sound. Better to have the faders in Pegel higher and the Windows volume lower, then the clips won't be too quiet.
- Pegel keeps these recording apps at 100 % itself so they don't make the clip even quieter. You don't need to set anything for this.
- **NVIDIA clips only contain your mic? (since 2.36.0)** The NVIDIA App records in a way that Pegel normally hides its mix from (so it doesn't end up twice in the Discord stream). Then the clip only has your microphone. Fix: Settings → Sound → turn on **“Clips with NVIDIA”**. Clips and Discord stream then work at the same time, as long as you stream the **game window** in Discord. If you stream the **whole screen**, viewers hear the game twice, so turn the switch off first.

Always choose your real microphone as the microphone in the clip app (with BEACN: “Microphone (BEACN Mic)”).

---

## 8. BEACN Mic and Mix Create

Pegel can **replace the BEACN app**. There's no separate BEACN page anymore, everything is with the matching device:
- **Microphone:** “BEACN Mic detected” card, sound, **light on the mic**, backups and “Use the BEACN app again”
- **Headphones:** listening device A/B and the headphones on the BEACN Mic
- **Mix Create** (its own page, only when connected): display, colors, knobs and buttons

The cards at the top of Microphone and Mix Create glow in your mic's light color or your accent color. With **effects** turned on they get brighter and sparkle when you speak or sound is playing. BEACN sections are marked with a small **BEACN** badge.

**Take over:** Microphone or Mix Create → **“Let Pegel take over”** → choose what you're listening through. This applies to both devices together.
- Pegel closes the BEACN app while it controls the devices. Both at the same time isn't possible.
- Your mic settings are **backed up automatically** on the first connection.
- Best not to switch in the middle of a Discord call, the sound drops out briefly.
- You can go **back** anytime with “Hand back”. The BEACN app then starts again.

**Microphone page with BEACN Mic:** everything about the mic is in one place and is set **directly in the mic**, no virtual cable needed:
- Gain, output
- Noise suppression, noise gate, compressor
- S sounds, clarity, bass and the equalizer in the mic
- **Sound:** Natural, Clear, Bassy, Warm, Podcast or Studio (inspired by a Shure SM7B), with one click. Pegel sets the equalizer, compressor, S sounds and clarity directly in the mic (a backup is made once first). You can fine-tune the equalizer by hand afterwards. Needs firmware 1.3 or later.

**“Set up automatically”** measures your BEACN Mic:
- You don't need to change anything beforehand. If needed, Pegel takes over the mic from the BEACN app by itself, measures exactly the BEACN Mic (no matter which microphone is the Windows default), unmutes it in Windows, sets it to 100 % and allows microphone access in Windows as far as possible without admin rights.
- Pegel always measures the real microphone “Microphone (BEACN Mic)”, never the BEACN app's routing devices such as “Audience Mix”, “Voice Chat Mic” or “VOD Track”. Without a Mix Create, these are attached to the BEACN Mic as well.
- A backup is made before measuring.
- During the 12 seconds noise suppression, gate and compressor are briefly off so Pegel hears your real microphone. Afterwards they turn back on by themselves.
- Then Pegel sets gain, output, noise suppression, noise gate and compressor to match. Tone, equalizer and lighting stay as they are. So you keep your chosen sound after measuring again.

**Where to find what:**
- Connection and firmware: in the card at the top of Microphone or Mix Create
- **Listening device A/B** to switch, for example AirPods and headphones on the mic (Headphones)
- Headphones on the mic: volume, own voice, headphone type (Headphones)
- **Light on the mic** with a preview ring in your colors (Microphone)
- Mix Create display (Mix Create page) in ten designs (Glass, Glass + bars, Fill level, Neon, Analog, LED, Pegel, Bars, Minimal, Bold). **Glass** looks like the status tiles in Pegel. **Glass + bars** shows the volume as a big glowing bar. **Fill level** (since 2.45) fills each card like a glass with the channel colour, with a wave on top. **Neon** runs a glowing tube around the card, the louder the further, in front of a retro grid. **Analog** shows warmly lit needle meters like on old mixing desks. **LED** shows light segments like on a pro console. The display only gets a new image when something changes (e.g. when you turn a knob), and then only for the changed faders. That saves processing time (no glitter since 2.22).
- **Knob colors:** every channel and the output get their own color for the display and button light, e.g. Game in green. The colorful field at the end opens the free color picker. The channel color also applies in the mixer.
- **Backups** for restoring and **“Use the BEACN app again”** (Microphone; without a mic on the Mix Create page)

**Mix Create:**

| Control | What it does |
|---|---|
| Knobs | Volume of the Pegel channels, the last one is the output |
| Press a knob | Mute on and off |
| Mic knob | A separate knob for your microphone like in the BEACN app: turn = microphone volume in Windows, press = mute the microphone (applies everywhere, including Discord). Sits first by default, can be turned on and off under “Knobs and buttons”, colour under “Knob colors” |
| Knob order | Drag a knob in the display preview (top of the Mix Create page) with the mouse or your finger to the spot where it should sit on the Mix Create, e.g. the mic in third place. With more than four knobs, every display page is shown as its own picture and you can drag between pages too. The output always stays on the far right. “Reset order” brings back the normal order. The order in the Pegel mixer is not affected |
| Arrow buttons | Next page of channels |
| Mix button | Switch listening device A/B |
| Buttons below the knobs | **Freely assignable** (load profile, next profile, microphone mute, switch listening device). Set on the Mix Create page; a **button test** shows which button it is when you press it |

---

## 9. Updates

Pegel checks for updates every 10 minutes by itself. When there's a new version, a notice slides in at the top of the window, no matter which page you're on, and Windows briefly shows a message at the Pegel icon at the bottom right. In the notice you'll find **“What's new?”**. A click on **“Update now”** downloads the update, checks it and restarts Pegel. Your settings are kept. To check yourself: Settings → App → “Check for updates”.

What changed in each version is listed in **AENDERUNGEN.md** in the Pegel folder (German) and in the [versions on GitHub](https://github.com/kaeyner/pegel/releases).

---

## 10. If something doesn't work

| Problem | Solution |
|---|---|
| An app is silent or Pegel shows “restart” | Close the app once and open it again |
| Games are quieter with Pegel than without | Look at the **status light** in the settings: does Windows turn games down as soon as Discord is running? Then “Turn off”. Is the game below 100 % in Pegel? Then “Set to 100 %”. Up to 2.34, Pegel converted an app's Windows volume incorrectly when it first detected it (50 % became an audible 25 %); fixed in 2.35.0 |
| Something is too quiet in the stream | Stream protection on? **Attenuation at 0 %** in Discord? “Do nothing” under Windows Sound → Communications? |
| My voice is doubled in the stream | In Pegel “Stream off” on the microphone, and in Windows “Listen to this device” off (Pegel shows a notice for this) |
| Someone hears themselves twice / echo | Microphone “Set up automatically”, headphones a bit quieter, don't use speakers, echo cancellation on in Discord |
| Voices in clips are quiet | See [Recording clips](#7-recording-clips) |
| Sound crackles or stutters | Settings → Sound → turn on “Extra stable” |
| Discord bar stays green all the time / others hear my background noise | The noise gate must close the pauses. BEACN Mic: run **“Measure again”** once or Microphone → **Noise gate** → raise the “From” threshold until the bar drops in silence. Alternatively move the Discord sensitivity slider far enough to the right that it doesn't trigger in silence |
| I come across sometimes louder, sometimes quieter | BEACN Mic: run **“Measure again”** once. With Pegel's microphone effects: turn on **volume leveling** (on by default) |
| My voice sounds choppy / word endings are missing | Usually the noise gate cuts off too early. BEACN Mic: run **“Measure again”** once. In Discord **don't push the sensitivity slider too far to the right** |
| Discord says “we're not detecting any input from your mic” (error 3002) when you stay quiet for a while | Up to 2.45, Pegel sent complete silence during pauses when the noise gate closed fully. Discord takes that for a broken mic. From 2.46.0 Pegel adds an inaudibly quiet noise floor, so the message stays away. If it still shows up: check in Discord that Pegel's path is picked as the mic (“Mic Relay” or “CABLE Output”) |
| “Set up automatically” doesn't hear me | Since 2.23.1 only the actual measurement decides whether your voice came through. It is generous, even with distance to the mic or two people in the room. If the message still appears: first the **microphone permission**: Windows Settings → Privacy → Microphone: turn on “Microphone access” and, at the very bottom, “Let desktop apps access your microphone”. Pegel offers a button for this. Then: the right microphone as Windows default, not muted/at 0, move closer (about a hand's width) and speak at normal volume |
| Discord sounds (someone joins/leaves) are quiet or missing, voices are normal | Update Pegel to 2.24.1 or newer and raise the **“Sounds”** bar in the chat channel. Discord → Settings → Notifications → Sounds: “User Join”/“User Leave” on? The sounds always play on the **Windows default device**, not Discord's output device: if Windows is set to another device, you hear them there. If that doesn't help: Windows Sound → Communications → **“Do nothing”** and restart Discord |
| Discord: “Output device to Default” | In Discord under Voice & Video set the output device to “Default” and restart Discord |
| Mix Create display freezes | Mix Create → “Reconnect display”, if necessary unplug the USB cable briefly and plug it back in |
| Pegel doesn't respond at all | Bottom right next to the clock, right-click the Pegel icon → Quit, then “Pegel starten” |
| Antivirus reports Pegel or closes it by itself | A false alarm because Pegel isn't widely known (yet). In the Defender window choose **“Allow on device”** once. Pegel is signed. Under **Settings → App → Trust Pegel** you register the signature as trusted on your PC with one click |

Pegel restores all apps by itself when quitting, when signing out and even after a crash.

---

## 11. Quitting or removing Pegel

- **Quit:** right-click the Pegel icon next to the clock → Quit, or press and hold “Quit Pegel” under Settings → App. All apps then play as usual again.
- **Remove:**
  1. In the settings turn off “Start with Windows”.
  2. Quit Pegel.
  3. Delete the Pegel folder.
  4. If you like, also `%APPDATA%\Pegel`. Your settings and the BEACN backups are stored there.

Pegel doesn't install anything in Windows and doesn't send any data. It only asks GitHub whether there's a new version.

---

## 12. For tinkerers: build it yourself

Open the Pegel folder in your AI tool (Claude Code, Cursor, Copilot etc.) and describe what you want. Everything technical for the AI is in **AGENTS.md** (for Claude additionally in **CLAUDE.md**). The source code and its comments are in German.

| File | Contents |
|---|---|
| `index.html` | User interface (look, pages, setup check) |
| `motor/Programm.cs` | Control: detect apps, reroute, save, report a problem |
| `motor/Programm.Server.cs`, `Programm.Extras.cs`, `Programm.Beacn.cs` | small server; profiles, automatic movie mode, distance; BEACN connection |
| `motor/Audio.cs` | Sound: capture, mixing, headphone sound, equal loudness, microphone effects, measuring |
| `motor/test/klangtest.ps1` | Sound test: checks movie mode, equal loudness and space with test signals |
| `motor/Beacn.cs`, `motor/Pult.cs` | BEACN Mic and Mix Create |
| `motor/Extras.cs` | Keyboard shortcuts and on-screen display |
| `motor/Update.cs` | Updates |
| `motor/bauen.cmd` | builds `Pegel.exe` |
| `Pegel starten.vbs` | builds if needed and starts |
| `sprachen/` | Translations (English, Turkish) in `texte-*.tsv`, tool `sprachen.mjs` |

**Note:** an update overwrites your own changes. Pegel backs them up first under `Sicherungen\`. If you only change Pegel for yourself, delete `motor/update-quelle.txt`, then no more updates will come.
