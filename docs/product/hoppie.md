# Hoppie

Hoppie is Hopmigo’s original rabbit guide. It lives in a floating layer above the app, answers questions about using Hopmigo, and reacts to what is happening. Everything on this page is in the current build; the images come from the isolated demonstration stack.

![Twelve of Hoppie's poses](../../assets/hoppie/poses.webp)

## How it is drawn

- **70 raster poses** (WebP, 251 × 247), from resting and thinking to celebrating and asleep.
- **A rigged resting pose.** The body and each ear are separate layers, so the ears can twitch while the body breathes.
- **Decoded before shown.** Each pose is fetched and decoded before it is swapped in, so Hoppie never flashes a blank or half-painted image. If a pose fails to load, the current one stays.
- **Small movements** (hops, dips, settles) use squash and stretch on transform only.

## Contextual help

![Hoppie answering how to accept a join request](../../assets/hoppie/help.webp)

Open Hoppie with **Ask Hoppie** and type a question. Answers come from a written help guide that ships with the app and is matched on the device: there is **no AI model and no network call**. An answer can include a button to the screen it describes, such as *Open Inbox requests*.

## Drag and reposition

![Hoppie dragged across Discover and back](../../assets/hoppie/drag.gif)

- Drag with a mouse or finger, anywhere on the screen.
- From the keyboard, focus the launcher and use **Alt + arrow keys**.
- The position is saved on the device and does not change when the page scrolls.
- Hoppie keeps clear of the bottom navigation and the on-screen keyboard, and steps aside while a dialog is open.

## Sizes

![Hoppie at small, medium and large sizes](../../assets/hoppie/sizes.webp)

Small, Medium or Large, chosen in Preferences. On phones the screenshots in this repository use Small.

## Idle states

![Hoppie awake, resting and asleep](../../assets/hoppie/states.webp)

| State | When |
|---|---|
| Awake | During interaction; blinks every 5.5–10 seconds and twitches an ear every 14–26 seconds |
| Resting | After 75 seconds without interaction |
| Asleep | After 150 seconds, breathing slowly |
| Waking | Any interaction: lifts its head, wakes, stretches and sits up |

## Visibility preferences

| Setting | Options |
|---|---|
| Show Hoppie | On or off |
| Size | Small, Medium, Large |
| Animation | Full, Subtle, Off |
| Tips | Normal, Quiet, Off |

Preferences are stored on the device.

## Reduced motion

When the system asks for reduced motion, Hoppie holds still poses and the opening animation does not play. The *Animation* preference can also be set to *Subtle* or *Off* for people who want less motion only in Hopmigo.

## The opening animation

![Opening animation](../../assets/motion/opening-animation.gif)

Hoppie hops in, becomes the Hopmigo mark, a route traces around it and the wordmark appears. It plays:

- only on the landing page, for visitors without a stored session;
- at most once per browser session;
- never under reduced motion.

It runs on a small custom clock rather than an animation library.

## Limits

- Hoppie can overlap content near the corner of the screen on narrow phones until it is dragged elsewhere.
- Help covers using Hopmigo only. It is not a support channel.
