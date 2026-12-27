# TE OP-1 Field

A skin for [Diri](https://github.com/cristicretu/diri), after the Teenage Engineering OP-1 Field (2022).

![Diri with the OP-1 Field skin](preview.png)

## Install

```sh
diri --plugin add cristicretu/diri-skin-op1-field
```

Allow it in Settings > Plugins, then pick it in Settings > Appearance > Skin.

It is two JSON files. It runs no code and asks for no permissions.

The metal frame, raised keys and black display need a Diri with [hardware skins](https://github.com/cristicretu/diri/pull/1765). An older Diri shows the same skin flat: grey panels, black outlines and a light code block.

## What is what

| On the OP-1 Field | In Diri |
| --- | --- |
| Aluminum frame | The window's edge |
| Tiles and the black gaps between them | Sidebar rows, trays, dividers |
| Raised keys | Buttons, the message box, the row under the pointer |
| Black keys | The open session, the selected tab |
| Orange encoder | Send |
| Display | Pane titles, code and terminals |
| Tape | The conversation. Red is you, blue is the agent, each tick is a prompt, and the playhead is where you are reading. The reels turn while the agent works |
| Speaker | The empty part of the sidebar |

## Colors

Sampled from Teenage Engineering's product photos and the OP-1 Field user guide.

| Part | Color |
| --- | --- |
| Frame, lit and in shade | `#CDCDCD` `#A3A3A3` |
| Tiles | `#DEDAD8` |
| Keycaps | `#E7E3E1` |
| Gap between keys | `#0B0F13` |
| Black key | `#1A1A1B` |
| Orange encoder | `#E13C03` |
| Display text | `#E6E5DA` |
| Display red, blue, ochre | `#EF3E23` `#4D7DA9` `#B38E5E` |

The OP-1 Field has no green. Added lines and passed checks use a teal from its display, darkened for the light panels. The brighter terminal colors are lightened from display colors so they stay readable.

Text is set in Helvetica Neue, the closest macOS font to the guide's Univers Next.

## License

MIT. Not affiliated with Teenage Engineering.
