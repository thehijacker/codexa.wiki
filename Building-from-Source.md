# Building from Source

If you prefer to run Codexa without Docker, you can build and run it directly from source.

## Requirements

- Node.js ≥ 18
- npm

## Steps

```bash
git clone https://github.com/thehijacker/codexa.git
cd codexa
cp .env.example .env
```

Edit `.env` and set at minimum:

```bash
JWT_SECRET=your_very_long_random_secret_here
```
Then install dependencies and start:

```bash
npm install
npm start
```

Codexa will be available at **http://localhost:3000** (or the port set in `.env`).

## Notes

- The `data/` directory will be created automatically on first run.
- All environment variables from the [[Configuration]] page are supported via the `.env` file.