# Physics Row Lab

A mechanics practice quiz that mixes concept questions with equation solving, organized by unit and row (101 to 127).

- 151 concept questions and 111 multi-step problems
- Problems get new numbers every time you open them
- Hints, then the starting equation, then a full worked solution
- Feedback on common mistakes such as wrong signs, missed unit conversions, and sine/cosine mix-ups
- Switch between g = 9.8 and g = 10
- Progress is saved in your browser

| Unit | Rows |
| --- | --- |
| 1D Kinematics | 101 to 104 |
| 2D Kinematics | 105 to 108 |
| Laws of Motion | 110 to 113 |
| Force Applications | 114 to 117 |
| Circular and Torque | 118 to 121 |
| Work and Energy | 122 to 127 |

## Put it online with GitHub Pages

1. Create a new public repository, for example `physics-row-lab`.
2. Choose **Add file > Upload files**, drop in `index.html` and `README.md`, and commit.
3. Open **Settings > Pages**. Under **Build and deployment**, pick **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/physics-row-lab/`.

Link straight to a row by adding it to the address, like `#row-112`.

## Editing

Everything is in `index.html`, with no build step. Concept questions are `C(row, question, [right answer, wrong, wrong, wrong], hint, explanation)`. The right answer goes first and the page shuffles the choices.
