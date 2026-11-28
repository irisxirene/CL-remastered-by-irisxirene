# CLR_irisxirene

A soft navy & purple theme for [Vencord](https://vencord.dev) by **irisxirene**, based on [ClearVision v7](https://github.com/ClearVision/ClearVision-v7), with a layout inspired by Chillax.

It keeps ClearVision's chat style and adds a floating-window layout, frosted-glass menus, a pastel palette and gentle animations, all of which you can tweak or switch off from one settings file.

<!-- Add a screenshot: put an image in the repo (e.g. screenshots/preview.png) and uncomment the line below -->
<!-- ![CLR_irisxirene preview](screenshots/preview.png) -->

## Features

- **Floating layout**: the app sits in a rounded, blurred window; the user panel, member list and profile panel float as rounded cards
- **Palette**: navy `#374a76`, purple `#826aa7`, sky `#7babdd`, mist `#d2dbea`, frost `#dfe8f1`, with a background painted from it (or use your own image)
- **Your name in the title bar** with a flowing gradient shimmer
- **See-through message box** with your own placeholder text
- **Channel list**: pill rows, hover slide, glowing marker on the selected channel, pulsing unread dot, gradient category names
- **Frosted-glass** right-click menus, tooltips and emoji picker, with a sliding hover pill
- **Voice & calls**: one pill-shaped call bar with springy buttons, people sliding into voice channels, a breathing ring and glowing name for whoever is speaking, mute/deafen icons that pop in, a pulsing speaker icon on the channel you're in, video tiles that spring in
- **Small touches**: ping highlight, pill reactions, hidden scrollbars (or slim auto-hiding ones), pinned *Read All* button, hidden *Discover* / *Add a Server* buttons
- **People**: member list hover slide with a glowing avatar, status-colored glow on member and DM avatars, profile popouts with a gradient border
- **Polish**: rounded code blocks, glowing reply lines, bouncing palette-colored typing dots, glowing backdrop on opened server folders
- Works with all four Discord appearances (Light, Ash, Dark, Onyx) and respects **Reduce Motion**

## Install

1. Download [`CLR_irisxirene.theme.css`](CLR_irisxirene.theme.css).
2. Put it in your Vencord themes folder: `%appdata%\Vencord\themes`
   (or in Discord: **Settings → Vencord → Themes → Open Themes Folder**).
3. In **Settings → Vencord → Themes**, turn it on and turn off any other theme.
4. Press **Ctrl+R** to reload Discord.

Only `CLR_irisxirene.theme.css` needs downloading: it loads the rest of the styling from this repo automatically, so you get updates without reinstalling.

## Customize

Open `CLR_irisxirene.theme.css` in any text editor. Every setting has a comment explaining what it does and which values to use. For example:

```css
--watermark-name: "irisxirene";   /* the name in the title bar */
--main-color: #826aa7;            /* accent color */
--window-blur: 6px;               /* 0px if scrolling feels slow */
--message-animation: none;        /* turn off an animation */
```

Save, then press **Ctrl+R** in Discord. Delete a line to go back to its default.

To use a picture as the background, replace the `--background-image` block with:

```css
--background-image: url(https://your-image-link.jpg);
```

## Files

| File | What it is |
|---|---|
| `CLR_irisxirene.theme.css` | The file you install: settings only |
| `CLR_irisxirene-core.css` | All the styling, loaded by the file above (no need to edit) |
| `build-local.py` | For development: `python build-local.py` joins both into `CLR_irisxirene-local.theme.css`, so you can test changes before pushing them |

## Credits

- Based on [ClearVision v7](https://github.com/ClearVision/ClearVision-v7) by the ClearVision Team (Apache-2.0 license). ClearVision's CSS is loaded from their hosted files, not copied into this repo.
- Layout (floating window, pill inputs, one-pill call bar) inspired by the Chillax theme. No Chillax code is used; all styles here are written from scratch.
- The *Read All* button comes from Vencord's **ReadAllNotificationsButton** plugin; this theme only restyles it.
