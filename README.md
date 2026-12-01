# Vibed Closet

> A personal, vibe-coded fork of [Libre Closet](https://github.com/Lazztech/Libre-Closet). Your wardrobe. Your data.

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Fork of Libre Closet](https://img.shields.io/badge/fork%20of-Lazztech%2FLibre--Closet-555?logo=github)](https://github.com/Lazztech/Libre-Closet)
[![Vibe coded](https://img.shields.io/badge/vibe%20coded-with%20Claude-d97757)](#-about-this-fork)

## 🧪 About this fork

**Vibed Closet is a custom version of [Libre Closet](https://github.com/Lazztech/Libre-Closet)**, the free, self-hosted wardrobe organizer by [Lazztech LLC](https://lazz.tech/about). I use it on my own Home Assistant box and added a few things I wanted.

**It's vibe coded.** Pretty much everything this fork adds was written by an AI coding assistant (Claude), with me describing what I wanted and testing the result. It has automated tests and runs fine for me, but it hasn't had the careful human review the original project gets. Use it at your own risk, and keep backups (there's an export button now).

**What this fork adds on top of Libre Closet:**

- **Wear stats & cost per wear**: times worn, last worn, cost per wear, and a stats page with your most worn and neglected clothes
- **Laundry tracking**: clothes go into the laundry when you mark an outfit worn; empty the basket in one tap
- **Tags, prices & extra filters**: filter by tag, laundry, or "not worn in 90+ days"
- **Outfit shuffle**, a **packing list** for any date range, and **automatic garment color** from the photo
- **Export / import** of your whole wardrobe (data + photos) as one zip
- **Optional local AI try-on** ([CatVTON](https://github.com/Zheng-Chong/CatVTON)): one click downloads the model; renders on a modest CPU (~1.5 GB RAM) or on another machine with a GPU
- **Home Assistant add-on** with automatic updates
- A switch to turn off the weather lookup, so it can run fully offline

**Not affiliated with Lazztech.** All credit for Libre Closet itself goes to Lazztech LLC and its contributors: it's crafted and engineered with care and intention by [Lazztech LLC](https://lazz.tech/about) 🖤. Please report problems with this fork's features here, not upstream. Like the original, this fork is licensed under the [GNU AGPL-3.0](LICENSE).

Everything below is the original Libre Closet README, updated where this fork differs.

---

## Significant News (upstream Libre Closet)

**`v0.6.0` Weather Forcasting - October 5, 2026**

You can see an overview of the weather forecast for your area when you're scheduling out your outfits. Want to know more about a specific important date? Tap on the weather preview label on the calendar day card and you'll see more detail about the weather forecast for that day!

**`v0.4.0` Wardrobe Sharing - June 13, 2026**

You can now share your Libre Closet wardrobe with your friends, or for the stylists out there, you may now use this tool to manage your client's wardrobes!

To share your wardrobe, navigate to your profile (either through the hamburger menu on mobile, or the navbar on desktop), click on "Wardrobe Sharing", then click "Create Invite Link", copy the link and send it to your friend. Have them do the same if you would like to share both ways.

Or from the same wardrobe sharing page, if you would like grant someone else permissions to manage your wardrobe then select the permission drop down and choose "Can edit", copy the invite link, and send it to your stylist friends.

#### Release

- `v0.6.0 - October 5, 2026`: Weather forecast info for outfit scheduling, Danish language support, and bug fixes
- `v0.5.1 - September 10, 2026`: Save confirmations, Camera option for garment photo upload, and outfit builder fix
- `v0.5.0 - June 26, 2026`: Added garment color combination support, washing details, acquisition date, archival, and cloning
- `v0.4.1 - June 15, 2026`: Fixed disable register functionality
- `v0.4.0 - June 13, 2026`: Added wardrobe sharing from one user to another with either view only or edit permissions

For full details refer to the [CHANGELOG](CHANGELOG.md).

---

## Quick start

**Home Assistant:** add `https://github.com/coffeec0der/vibed-closet` under Settings → Add-ons → Add-on Store → ⋮ → Repositories and install **Libre Closet (vibed)**. See [Home Assistant add-on](#home-assistant-add-on).

**Docker** (amd64):

```bash
docker run -d \
  -p 3000:3000 \
  -v vibedcloset_data:/data \
  ghcr.io/coffeec0der/amd64-vibed-closet:latest
```

Open [http://localhost:3000](http://localhost:3000). No account required by default.

The original Libre Closet image (`ghcr.io/lazztech/libre-closet`) and its public demo at [librecloset.lazz.tech](https://librecloset.lazz.tech) don't include this fork's features.

---

## Screenshots

Note, these screenshots are taken of the web application viewed as an installed standalone PWA. This tool may also be used like a traditional web app in the browser.

| Wardrobe (Mobile)                                                    | Outfits (Mobile)                                               | Outfit Schedule (Mobile)                                               | Outfit Builder (Mobile)                                        |
| -------------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------- |
| ![Wardrobe grid](public/assets/screenshots/Screenshot_mobile_1.webp) | ![Outfits](public/assets/screenshots/Screenshot_mobile_2.webp) | ![Outfit Schedule](public/assets/screenshots/Screenshot_mobile_3.webp) | ![Outfit ](public/assets/screenshots/Screenshot_mobile_4.webp) |

| Wardrobe (Desktop)                                            | Outfits (Desktop)                                       | Outfit Schedule (Desktop)                                       | Outfit Builder (Desktop)                                      |
| ------------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------- |
| ![Wardrobe grid](public/assets/screenshots/Screenshot_1.webp) | ![Outfits](public/assets/screenshots/Screenshot_2.webp) | ![Outfit Schedule](public/assets/screenshots/Screenshot_3.webp) | ![Outfit detail](public/assets/screenshots/Screenshot_4.webp) |

---

## Features

- **Garment catalog** - name, category, brand, size, colors, notes, photo
- **Customizable categories** - custom category support with filtering and input suggestion as you type
- **Outfit builder** - combine garments into saved looks with the Clueless inspired outfit builder
- **Outfit Scheduling** - schedule out multiple outfits for given days through the week and get a view of what you've worn
- **Weather Forecasting** - see weather forecasts while scheduling outfits for your important upcoming days
- **Image Background Removal** - Images automatically have their backgrounds removed and optimized WebP upon upload
- **Wear stats & cost per wear** - times worn, last worn, cost per wear, and a stats page with your most worn and neglected clothes
- **Laundry tracking** - garments go into the laundry when you mark an outfit worn; empty the basket in one tap
- **Tags, price & filters** - tag garments, record prices, filter by tag, laundry, or "not worn in 90+ days"
- **Outfit shuffle** - a random outfit from your clean clothes
- **Packing list** - every garment scheduled in a date range, with a checklist
- **Automatic color** - the main color is detected from the photo when you add one
- **Export / import** - download your whole wardrobe (data + photos) as a zip, and import it on any instance
- **AI try-on (optional, fully local)** - see an outfit on a photo of yourself. One click in Try-on settings downloads the model into the data folder; renders on this server's CPU (~1.5 GB RAM) or on another machine (e.g. a gaming PC) when it's online
- **Offline-ready PWA** - install to home screen, works without internet
- **Optional auth** - run open for personal use or enable JWT accounts for multi-user
- **S3 or local storage** - local disk by default, swap to any S3-compatible provider
- **SQLite or PostgreSQL** - SQLite by default, PostgreSQL for scale
- **Multi-language** - UI available in English, Italian, French, Russian, German, Spanish, and Danish

#### Performance

Libre Closet is now more performant, making more efficient use of your existing hardware!

We've [refactored the server](https://github.com/Lazztech/Libre-Closet/pull/79) resulting in nearly a 2x throughput increase, almost half the latency, and the lighthouse speed score has gone from [68/100](https://storage.googleapis.com/lighthouse-infrastructure.appspot.com/reports/1779424001828-3096.report.html) to [99/100](https://storage.googleapis.com/lighthouse-infrastructure.appspot.com/reports/1779843850519-27579.report.html).

| Metric       | Before       | After        | Change      |
| ------------ | ------------ | ------------ | ----------- |
| Requests/sec | 1,188.10     | 2,091.64     | **+76.05%** |
| Latency avg  | 7.90 ms      | 4.24 ms      | **–46.33%** |
| Latency p50  | 7.00 ms      | 4.00 ms      | **–42.86%** |
| Latency p99  | 18.00 ms     | 11.00 ms     | **–38.89%** |
| Throughput   | 26.39 MB/sec | 44.30 MB/sec | **+67.87%** |

---


## AI try-on

Try-on is optional and runs entirely on your own hardware. Open **Try-on → Try-on settings** and click **Download try-on model**: Libre Closet downloads a Python runtime, PyTorch (CPU) and the model weights into `TRYON_DIR` (about 6-7 GB of disk). Nothing is added to the Docker image.

- **On this server:** renders on the CPU in the background, one garment at a time, using about 1.2 GB of RAM at 384 × 512 (the model weights are memory-mapped from disk on top of that, as reclaimable cache). Expect several minutes per garment on a small machine.
- **On another machine:** download `worker.py` from the settings page onto a PC with a GPU, run `python worker.py serve --models ./models`, and enter its URL. Jobs wait in the queue while that machine is offline.

The model is [CatVTON](https://github.com/Zheng-Chong/CatVTON) (weights CC BY-NC-SA 4.0, non-commercial) on Stable Diffusion 1.5 inpainting, with SegFormer for the clothing mask. Tops, bottoms, dresses and outerwear can be tried on; shoes and accessories are skipped.

**Home Assistant add-on:** the models are excluded from Home Assistant backups automatically.

---

## Self-hosting

Libre Closet requires just one, easy to deploy and host docker container! It defaults to sqlite, and local filestorage so you don't need to worry about the headache of hosting and maintaining a postgres db and redis instance.

### Docker (recommended)

```bash
# SQLite + local storage (simplest); this fork's image is amd64 only
docker run -d \
  -p 3000:3000 \
  -v vibedcloset_data:/data \
  ghcr.io/coffeec0der/amd64-vibed-closet:latest
```

### Home Assistant add-on

Add this repository in Home Assistant: **Settings → Add-ons → Add-on Store → ⋮ → Repositories** → `https://github.com/coffeec0der/vibed-closet`, then install **Libre Closet (vibed)** and turn on **Auto update**. GitHub Actions builds the image on every push to `main` and bumps the add-on version, so updates arrive by themselves. Options and details: [ha-addon/libre_closet/DOCS.md](ha-addon/libre_closet/DOCS.md).

### docker-compose

```yaml
services:
  vibed-closet:
    image: ghcr.io/coffeec0der/amd64-vibed-closet:latest
    ports:
      - '3000:3000'
    volumes:
      - vibedcloset_data:/data
    environment:
      AUTH_ENABLED: 'false'
      PWA_ENABLED: 'true'
      DATA_PATH: /data
    restart: unless-stopped

volumes:
  vibedcloset_data:
```

### Build from source

```bash
git clone https://github.com/coffeec0der/vibed-closet
cd vibed-closet
cp .env .env.local     # override defaults locally (gitignored)
npm install
npm run start:prod
```

---

## Configuration

`.env` contains committed defaults. Override any value via a `.env.local` file (gitignored) or by passing real environment variables to Docker.

| Variable                           | Description                                    | Default        | Example                                                                                   |
| ---------------------------------- | ---------------------------------------------- | -------------- | ----------------------------------------------------------------------------------------- |
| `APP_NAME`                         | Display name shown in the UI and navbar        | `Libre Closet` | `My awesome Closet manager`                                                               |
| `DATA_PATH`                        | Directory for SQLite DB and uploaded files     | `./data`       | `./libre-closet-data`                                                                     |
| `AUTH_ENABLED`                     | Enable JWT user accounts and login             | `false`        | `true`                                                                                    |
| `DISABLE_REGISTRATION`             | Disallows user sign ups when true              | `false`        | `true`                                                                                    |
| `PWA_ENABLED`                      | Enable service worker and PWA install prompt   | `false`        | `true`                                                                                    |
| `SUPPORTER_PROMPT_ENABLED`         | Show the "support the project" nudge modal     | `true`         | `false`                                                                                   |
| `WEATHER_ENABLED`                  | Set `false` to disable weather (fully offline) | `true`         | `false`                                                                                   |
| `CURRENCY`                         | ISO 4217 currency for garment prices           | `EUR`          | `USD`                                                                                     |
| `TRYON_DIR`                        | Where the try-on runtime and models are stored | `DATA_PATH/tryon` | `/share/libre-closet-tryon`                                                           |
| `WEATHER_CACHE_TTL_MS`             | How long Open-Meteo forecasts are cached (ms)  | `1800000`      | `3600000`                                                                                 |
| `ACCESS_TOKEN_SECRET`              | JWT signing secret - **change for production** | `ChangeMe!`    | `u9n8c2y847rfctb23468tcb689f243`                                                          |
| `DATABASE_TYPE`                    | `sqlite` or `postgres`                         | `sqlite`       | `postgres`                                                                                |
| `DATABASE_HOST`                    | Postgres host                                  | -              | `192.168.10.5`                                                                            |
| `DATABASE_PORT`                    | Postgres port                                  | `5432`         | `9867`                                                                                    |
| `DATABASE_USER`                    | Postgres user                                  | -              | `postgres`                                                                                |
| `DATABASE_PASS`                    | Postgres password                              | -              | `7yfhcn2349cr32f`                                                                         |
| `DATABASE_SCHEMA`                  | Postgres schema                                | `postgres`     | `libre-closet-schema`                                                                     |
| `DATABASE_SSL`                     | Use SSL for Postgres                           | `false`        | `true`                                                                                    |
| `FILE_STORAGE_TYPE`                | `local` or `object` (S3)                       | `local`        | `object`                                                                                  |
| `OBJECT_STORAGE_ACCESS_KEY_ID`     | S3 access key                                  | -              | `AKIAIOSFODNN7EXAMPLE`                                                                    |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | S3 secret key                                  | -              | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`                                                |
| `OBJECT_STORAGE_ENDPOINT`          | S3-compatible endpoint URL                     | -              | `https://s3.example.com:8443`                                                             |
| `OBJECT_STORAGE_REGION`            | S3 region                                      | `us-east-1`    | `us-west-1`                                                                               |
| `OBJECT_STORAGE_BUCKET_NAME`       | S3 bucket name                                 | `libre-closet` | `my-awesome-closet-manager-bucket`                                                        |
| `EMAIL_FROM_ADDRESS`               | From address for password reset emails         | -              | `LibreCloset@example.com`                                                                 |
| `EMAIL_TRANSPORT`                  | `gmail` or `mailgun`                           | `gmail`        | `mailgun`                                                                                 |
| `EMAIL_API_KEY`                    | Mailgun API key                                | -              | `fyhn2437cryb248cbrdc32`                                                                  |
| `PUBLIC_VAPID_KEY`                 | Web push - generate for production             | -              | `BEl62iUYgUivxIkv69yViEuiBIa-Ib9-SkvMeAtA3LFgDzkrxZJjSgSnfckjBJuBkr3qBUYIHBQFLXYp5Nksh8U` |
| `PRIVATE_VAPID_KEY`                | Web push - generate for production             | -              | `UUxI4O8-FbRouAevSmBQ6o18hgE4nSG3qwvJTfKc-ls`                                             |

Generate JWT secret:

```bash
openssl rand -base64 60
```

Generate VAPID keys:

```bash
npx web-push generate-vapid-keys
```

---

## Development

### Prerequisites

- Node (see `.nvmrc`) - install via [nvm](https://github.com/nvm-sh/nvm)
- Docker (optional, for Postgres testing)

```bash
nvm install && nvm use
npm install
cp .env .env.local     # override defaults locally (gitignored)
npm run start:dev
```

### Scripts

```bash
npm run start:dev       # watch mode
npm run start:prod      # production
npm run test            # unit tests
npm run test:e2e        # Playwright end-to-end
npm run test:cov        # coverage
npm run precommit       # lint + test + lighthouse (run before committing)
```

### Migrations

```bash
# SQLite (build first due to config differences)
npm run build
npx mikro-orm migration:create --config mikro-orm.sqlite.cli-config.ts

# PostgreSQL
npx mikro-orm migration:create --config mikro-orm.postgres.cli-config.ts
```

### Docker build

```bash
# Build image
docker build --no-cache -f docker/Dockerfile . -t libre-closet:latest

# Cross-compile for linux/amd64 (e.g. building on Apple Silicon for a VPS)
docker buildx build --platform linux/amd64 --no-cache -f docker/Dockerfile . -t libre-closet:latest
```

---

## Deployment recommendations

For most self-hosters: deploy to a VPS via [Coolify](https://coolify.io/) or Portainer using the docker-compose above with SQLite + local storage. SQLite handles thousands of users without issue - see [DjangoCon 2023: Use SQLite in Production](https://youtu.be/yTicYJDT1zE).

If you need horizontal scaling later, switch to S3-compatible storage and add [Litestream](https://litestream.io/) for streaming SQLite backups before considering a PostgreSQL migration.

---

## Contributing

This is a personal fork. Issues and ideas for the fork's features are welcome here. For Libre Closet itself, please contribute to the [original project](https://github.com/Lazztech/Libre-Closet). Contributions must be compatible with the AGPL-3.0 license.

---

## License

[GNU AGPL-3.0](LICENSE)

---

## Star History (upstream Libre Closet)

[![Star History Chart](https://api.star-history.com/image?repos=Lazztech/Libre-Closet&type=date&legend=top-left)](https://www.star-history.com/?repos=Lazztech%2FLibre-Closet&type=date&legend=top-left)
