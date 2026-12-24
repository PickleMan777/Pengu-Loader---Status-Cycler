# Pengu-Loader---Status-Cycler
A lightweight Pengu Loader plugin that randomly rotates your League of Legends status message every 4 seconds. Fully customizable status list.

A simple **Pengu Loader plugin** that automatically cycles through a collection of predefined League of Legends status messages.

### Features
- Randomly selects a status message every 4 seconds.
- Prevents the same status from appearing twice consecutively.
- Fully customizable status message list.
- Lightweight, with minimal CPU and RAM usage.

### Installation
1. Install [Pengu Loader](https://pengu.lol/).
2. Download or clone this repository.
3. Place the plugin files in your Pengu Loader plugins directory.
4. Launch the League of Legends client.

### Customization

Open the JavaScript file and edit the `STATUSES` array:

```javascript
const STATUSES = [
  "probably losing LP",
  "1v9",
  "don't talk to me",
  "7 raccoons in a trenchcoat",
  "peak performance",
  "SCHIZO MAXXING",
  "meth abuse",
  "elo terrorist",
  "born to int"
];
```

Add, remove, or replace messages however you like.

### Configuration

Change the rotation interval by editing:

```javascript
const INTERVAL_MS = 4000;
```

The value is in milliseconds (`4000` = 4 seconds).

### Disclaimer
This is an unofficial community-made plugin for Pengu Loader. It is not affiliated with or endorsed by Riot Games.
