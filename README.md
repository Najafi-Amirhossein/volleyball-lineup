# Volleyball Lineup Trainer

Practice where volleyball players should stand in each of the six rotations. Drag the players onto the court, and the app points out overlap faults and compares your setup with common formations.

The whole app is a single HTML file. There is nothing to install, and it works offline. The interface is in English by default, with a button next to **Player names** to switch to Persian (Farsi).

**[Open the app](https://najafi-amirhossein.github.io/volleyball-lineup/)**

## Getting started

Open the [online version](https://najafi-amirhossein.github.io/volleyball-lineup/). To use it offline, download [index.html](index.html) and open it in a browser, or clone the repository:

```bash
git clone https://github.com/Najafi-Amirhossein/volleyball-lineup.git
```

When opened directly from disk, the app goes full screen on your first click. Press Esc to leave full screen.

## How to use it

1. Choose a mode: **Serve receive** or **Defense**.
2. Pick the setter's position, or step through the rotations with **Next rotation** and **Previous rotation**.
3. Move the players by mouse or touch. On a keyboard, use Tab to select a player and the arrow keys to move them.
4. Press **Evaluate**.

### Serve receive

The app checks each player against their neighbors:

- A back-row player must not be closer to the net than the matching front-row player (4 and 5, 3 and 6, 2 and 1).
- The left-to-right order must hold in each row (4, 3, 2 in front and 5, 6, 1 in back).
- Everyone must be inside the court.

For each overlap, it names the two players and shows how far out of place they are in meters. It also warns you when two players are almost level.

After evaluating, you see one to three common formations for that rotation, with notes on each player's job.

### Defense

Choose where the opponent's ball is: before the set, or an attack from position 4, 3 or 2. The evaluation shows which players are far from a standard defensive setup. Overlap rules don't apply during a rally, so this mode doesn't report overlap faults.

## Players

| Label | Role |
|:---:|---|
| S | Setter |
| OP | Opposite |
| OH1, OH2 | Outside hitters |
| MB1, MB2 | Middle blockers |
| L | Libero, replacing the middle blocker in the back row |

The lineup uses one setter. You can choose whether an outside hitter or a middle blocker serves after the setter, and give each player a name.

## Limitations

- Checks use the center of each player's marker. In a real match, referees look at foot position.
- The suggested formations are common choices, not the only correct ones. Your coach may prefer something else.
- Names, the serving order and the language are saved in your browser. Player positions are lost when you close or reload the page.

## Development

The app is plain HTML, CSS and JavaScript, with no dependencies or build step. The Vazirmatn font is embedded in the file.

Serve-receive formations are in the `REC` constant and defensive ones in `DEF`. Coordinates are in meters: distance from the left sideline, then distance from the net. Interface text for both languages is in `TXT`, and `PHRASES` translates the formation names and player notes.

## License

[MIT](LICENSE)
