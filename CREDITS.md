# Credits

## Exercise animations (`public/anim/`)

The exercise pose drawings come from the exercise art collected in
[GymMane](https://github.com/InlitX/GymMane) (`assets/art/`), which in turn comes from:

- [Workout Guide](https://github.com/bryllim/workout-guide) by [Bryl Lim](https://bryllim.com)
- [Everkinetic](https://github.com/everkinetic/data), the original pose artwork Workout Guide builds on

All of it is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), and the files in
`public/anim/` stay under that same license (see `LICENSE-ANIMATIONS.txt`).

**Changes made.** Each source file holds one SVG path per pose frame. Fitforg stores those frames unchanged in one
SVG per movement (`public/anim/<name>.svg`), with a shared view box so the frames line up, and renders a small WebP
still of one frame per movement for list thumbnails (`public/anim/thumb/`). The app picks which frames to play and in
what order for each exercise, and tints them with the app's colours. The drawing geometry is untouched. Each file
keeps the name of the drawing it comes from, so any animation can be traced back to its source.

Only the artwork was taken from GymMane, not its code. The rest of Fitforg is unaffected by this license.
