# Project
- Stack: Python NES emulator (pygame-ce, numpy, numba); core in nes_core/, entry main.py
- Run: `python main.py` | Test: `python -m unittest discover -s tests` | Install: `pip install -r requirements.txt`
- Skip: roms/, *.png, docs/ unless asked

# Rules
- Read only files needed; use grep/search before opening files.
- Edit with small diffs; never rewrite whole files.
- No explanations unless asked. Code + 1-line summary.
- Follow existing patterns, naming, folder structure.
- Ask before adding new dependencies.
- Never read or print .env or other secret files.
- After changes, run the tests and fix failures before reporting done.
