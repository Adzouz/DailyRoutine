# Daily Routine — Claude Instructions

## Stack

- Vue 2 (`vue@^2.6.11`) + Vue CLI 4
- `sass` (not `node-sass`) for SCSS
- `localStorage` for persistence, no backend

## Node compatibility

Node 17+ requires `NODE_OPTIONS=--openssl-legacy-provider` due to webpack 4 / OpenSSL conflict. Already set in `package.json` scripts — do not remove.

## Notification scheduling

Each item gets its own `setTimeout` (no `setInterval` polling). Logic lives in `List.vue`:

- `msUntilNext(hour, minute)` — calculates delay; if target passed within last 60s, returns 0 (fire immediately)
- `scheduleNotification(item)` — initial schedule
- `scheduleNextDay(item)` — called after firing, reschedules +24h
- `cancelNotification(item)` — clears timeout on item removal

## Key files

- `src/components/List.vue` — all app logic (list, scheduling, notifications)
- `src/App.vue` — requests notification permission on load
