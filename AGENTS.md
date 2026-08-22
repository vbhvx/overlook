<!-- senior-loop -->
# OverLook
A geospatial situational-awareness platform that ingests public signals — earthquakes, aircraft, weather, vessels, satellite passes, cameras, infrastructure — normalizes them into one spatial-temporal model, and serves them to a live map.

## Stack
Python, FastAPI, PostGIS, React, Vite, TypeScript, Vitest

## Run locally
```bash
make install
make api    # in-memory store, port 8000
make web    # separate terminal
```

## Check your work
```bash
make test
make lint
make test-pg   # PostGIS suite, run `make up` first
```

## Layout
- `backend/`: app, migrations, tests
- `deploy/`
- `frontend/src/`: api, components, hooks, lib, styles, types

## Rules
- Before writing code, explain your plan in plain English and wait for my OK.
- Make small changes: one slice a user can do end to end, readable in about two minutes.
- Never delete or rewrite files I did not mention.
- No new libraries, and no changes to stored data shapes, without asking.
- If the same bug survives two fixes, stop and tell me what you learned so I can restart clean.
- In your summary, point me to every changed line that touches money, deletes or reshapes data, controls access, or sends data outside the app.

## Done means
Tests and typecheck pass where the project has them, and I have opened the page and seen it work.
