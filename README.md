# webapp

## Install

```bash
install -Dm755 webapp ~/.local/bin/webapp
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

**Add a web app**
```bash
webapp add "Google Calendar" https://calendar.google.com ~/Pictures/calendar.png
```
Name, link, then icon. The icon can be a file, an image link, or `""` to use the site's own icon.

**Add with prompts**
```bash
webapp
```
Asks for the name, link and icon.

**List web apps**
```bash
webapp list
```

**Remove a web app**
```bash
webapp rm "Google Calendar"
```
Deletes the launcher and its icon.

**Use a specific browser**
```bash
WEBAPP_BROWSER=brave-origin webapp add "Gmail" https://mail.google.com ""
```
