<p align="center"><img src="https://raw.githubusercontent.com/Maamoru/Mamoru-FE/main/src/assets/brand/logo-full.png" alt="Mamoru" width="220"></p>
<h1 align="center">Guided physical play for early childhood.</h1>
<p align="center">An interactive physical play system that connects web games with IoT devices for early childhood motor and cognitive play 🌱</p>
<p align="center"><a href="https://maamoru.my.id">Live site</a> · <a href="https://github.com/Maamoru/Mamoru-FE">Frontend</a> · <a href="https://github.com/Maamoru/Mamoru-BE">Backend</a></p>

## Play that moves beyond the screen

Mamoru is built for children aged 3–6 playing alongside a parent or caregiver. Instead of passive screen time, digital prompts on the web app are answered through physical actions on connected IoT hardware across three interaction modes: **PRESS**, **SELECT**, and **MOVE**.

- **Game 1 — Teaji (`PRESS`).** Fill drink cups to target sizes (Small, Medium, Large, Extra Large) across 5 timed rounds using physical button input.
- **Game 2 — Feed 3 Mascot (`SELECT`).** Match colored food buttons (Meat, Water, Banana, Leaf) to requests from Giraffe, Crocodile, and Koala across 3 rounds with carry-over time.
- **Game 3 — Color Train (`MOVE`).** Place physical colored balls (Red, Green, Blue) into moving 5-wagon trains across 3 rounds with dynamic ball-pool tracking.
- **Caregiver Activity Insights.** Records non-clinical play summaries such as completion, attempts, and response accuracy to help parents follow play patterns at home.

## Repositories

| Repository | Purpose |
| --- | --- |
| [Mamoru-FE](https://github.com/Maamoru/Mamoru-FE) | React, Vite, TypeScript, Tailwind CSS, Framer Motion, and GSAP web app for landing, interactive games, and caregiver insights |
| [Mamoru-BE](https://github.com/Maamoru/Mamoru-BE) | Express, TypeScript, Prisma, PostgreSQL, and MQTT backend API and IoT bridge |
| [Mamoru-Game-1-2](https://github.com/Maamoru/Mamoru-Game-1-2) | ESP32 four-button IoT firmware for Game 1 (Teaji) and Game 2 (Feed 3 Mascot) over MQTT |
| [Mamoru-Game-3](https://github.com/Maamoru/Mamoru-Game-3) | Ball-detection IoT firmware for Game 3 (Color Train) over MQTT |

## Where we are

- **Deployed:** Landing page at [maamoru.my.id](https://maamoru.my.id) and backend health service at [api.maamoru.my.id/health](https://api.maamoru.my.id/health) connected to PostgreSQL and MQTT.
- **In progress / planned:** Prisma `Ms*`/`Tr*` domain schema, gameplay API & MQTT topic contracts, interactive game views, caregiver dashboard, and ESP32 firmware sketches.

Mamoru supports guided play and activity tracking at home. It is not a medical device, clinical assessment tool, or substitute for professional evaluation.

## Contributing

Open an issue in the relevant repository with steps to reproduce, expected vs. actual behavior, and your runtime or hardware setup.
