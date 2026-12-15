# joytrain

a personal tool for me to talk to claude to program my blocks/workouts into hevy.

i tell claude what i want (e.g. `@context/training-history.md program today, hip felt cranky tuesday on deadlift`). it writes a workout yaml in `workouts/`, pushes it to my hevy account with `hevy.py`, and i do the workout from the hevy app. `workouts/_block_log.md` keeps track of what's been programmed so far. how claude is supposed to do all this, plus the yaml format, is in [CLAUDE.md](CLAUDE.md).

## setup

needs hevy pro for the api key (https://hevy.com/settings?developer).

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
echo "HEVY_API_KEY=<your-key>" > .env
.venv/bin/python hevy.py sync-exercises
```

```bash
.venv/bin/python hevy.py push <file.yaml>            # create routine
.venv/bin/python hevy.py push <file.yaml> --update   # update the routine made from that file
.venv/bin/python hevy.py search "<name>"             # find hevy's name for an exercise
```
