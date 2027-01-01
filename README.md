# Loose hair

Loose hair for Blender, strand by strand, from a tight afro to long and straight. It rests on the head and shoulders, and fits any head shape.

![Ringlets, tight coils, and long straight hair](images/preview.jpg)

- **One part, many styles:** afro, coils, ringlets, waves, a bob, or long and straight
- **Locs and box braids** too
- **Real strands:** about 50,000 to 65,000 at Hero
- **Rests on what is under it:** the head, neck and shoulders, and a piece of clothing if you choose one
- **Fits any head** made with Human body, at any age
- **CC0:** free for anything, with no credit needed

## How to use it

Add an empty hair object, give it the **Loose hair** node group from `Loose hair.blend`, and choose your body under Body. It sits on [Human body](https://github.com/StoryUniverseStudio/human-body) and does nothing without one.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), where Hairstyle picks a look for you. For short, combed hair, use [Short hair](https://github.com/StoryUniverseStudio/short-hair).

## Looks

![An afro, waves, a bob, and long hair from the back](images/more.jpg)

The grey bodysuit is only for the pictures. It isn't included. These settings make each look. Locs and Plaited are 0 unless the notes under the table say otherwise:

| Look | Length | Layers | Stand up | Volume | Swept back | Curl | Curl size | Frizz | Lock size | Clumping | Hairs |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Afro | 75 mm | 0.25 | 0.92 | 1 | 0.45 | 1 | 5 mm | 0.6 | 4 mm | 0.6 | 70 |
| Tight coils | 150 mm | 0.9 | 0.22 | 1.6 | 0.35 | 1 | 8.5 mm | 0.12 | 7.5 mm | 0.8 | 110 |
| Ringlets | 340 mm | 0.6 | 0.08 | 1.6 | 0.45 | 1 | 16 mm | 0.15 | 14 mm | 0.8 | 90 |
| Waves | 420 mm | 0.35 | 0 | 1.4 | 0.62 | 0.22 | 50 mm | 0.15 | 20 mm | 0.6 | 120 |
| Bob | 270 mm | 0 | 0 | 1 | 0.45 | 0 | 12 mm | 0.25 | 8 mm | 0.6 | 120 |
| Long and straight | 550 mm | 0.15 | 0 | 1 | 0.62 | 0 | 12 mm | 0.25 | 8 mm | 0.6 | 120 |

![Locs from the front, and box braids from the front and back](images/locs.jpg)

**Locs:** Locs 1, Length 320 mm, Layers 0.7, Volume 0.6, Swept back 0.6, Lock size 24 mm, Frizz 0.2.

**Box braids:** Locs 1, Plaited 1, Length 480 mm, Layers 0.5, Volume 0.6, Swept back 0.6, Lock size 20 mm, Frizz 0.1, Hairs 90.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Body | The Human body to sit on |  |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Clothes | Something else for it to rest on, such as a shirt. Leave it empty for none |  |
| Rests on | A collection of other things it rests on, such as a desk. Leave it empty for none |  |
| Tucked left, Tucked right | How much of the hair at the front is tucked behind the person's own left or right ear. Under 1, some locks are left loose | 0 to 1 |
| Behind the shoulders | How much of the long hair lies down the back and stays there when they lean. Hair at the front needs tucking too | 0 to 1 |
| Hairs | For each square centimetre at Hero | 0 to 300 |
| Length | Of the longest hair, along the strand | 10 to 700 mm |
| Layers | 0 cuts everything to one level, like a bob. 1 makes every hair the same length | 0 to 1 |
| Stand up | 0 hangs under its own weight. 1 stands straight out, like an afro | 0 to 1 |
| Volume | How far it lies off the head | 0 to 3 |
| Parting | Where it parts. Positive is towards the person's own left | -50 to 50 mm |
| Swept back | 1 combs it straight back, with little parting | 0 to 1 |
| Curl | 0 is straight, about 0.3 is wavy, and 1 is full curls | 0 to 1 |
| Curl size | Across one curl | 2 to 50 mm |
| Frizz | Hairs that leave their curl | 0 to 1 |
| Lock size | Across the root of one lock of hair | 2 to 30 mm |
| Clumping |  | 0 to 1 |
| Locs | 1 turns every lock into one solid rope of hair. Use a Lock size of about 0.02 | 0 to 1 |
| Plaited | With Locs. 1 plaits each one, for box braids | 0 to 1 |
| Hairline | Moves the front up | -12 to 30 mm |
| Temples | How far the hair has gone back at the temples | 0 to 40 mm |
| Hair width |  | 0.02 to 0.2 mm |
| Seed |  | 0 to 1000 |

**Material slots:** Hair.

## Limits

- Hair too short to reach the ear, such as tight curls, can't be tucked. A few loose hairs still hang by the neck.
- Where hair meets something in Rests on, up to about 1% of the strand pieces near it can still cut a corner. Each strand stops at the first thing in its way, and strands don't pile up on each other.
- It's only for hair worn untied. For ponytails, buns and braids, use [Tied hair](https://github.com/StoryUniverseStudio/tied-hair).
- The strands don't move with wind or motion. They settle again when the body changes.
- Swept back at 1 still shows a little of the parting.
- At Background, a few hairs can pass through the skin.
- Strong light from the side gives dark hair a red-brown sheen.

## Where it comes from

It was made by eye, from general knowledge of how hair grows and falls.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.4.0:** adds Tucked left, Tucked right and Behind the shoulders. At 0, every hairstyle stays the same
- **1.3.0:** adds Rests on, so that long hair lies on a desk and doesn't go through it. With nothing chosen, every hairstyle stays the same
- **1.2.0:** hangs down when the head of a [Human figure](https://github.com/StoryUniverseStudio/human-figure) tilts, and rests better on clothes. On a body that isn't posed, with no clothes chosen, nothing changes
- **1.1.0:** adds Locs and Plaited, for locs and box braids. Both start off, and hair made with 1.0.0 stays the same
- **1.0.0:** first version
