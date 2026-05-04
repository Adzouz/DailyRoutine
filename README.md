# 📆 Daily Routine

A Vue.js app that sends browser notifications at scheduled times for your daily routine items.

## Features

- Add routine items with a name and time (hour:minute)
- Receive browser notifications when each item is scheduled
- Items persist across sessions via localStorage

## Requirements

- Node.js 17+
- A browser that supports the [Notifications API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API)

## Setup

```bash
npm install
```

### Development

```bash
npm run serve
```

### Production build

```bash
npm run build
```

### Lint

```bash
npm run lint
```

## How it works

Each routine item gets its own `setTimeout` scheduled to fire at the exact target time. No polling interval. On removal, the timeout is cancelled. After firing, the notification reschedules itself for the next day.
