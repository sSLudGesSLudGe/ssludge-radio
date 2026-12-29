# ssludge-radio
sSLudGe — 24/7 underground electronic music radio

## Checkpoint (recovery point)

From anywhere, after installing the terminal command once:

```bash
ssludge-checkpoint "describe what you are saving"
```

This commits any local changes, tags `checkpoint-YYYYMMDD-HHMM`, pushes `main` and the tag to `git@github-ssludge:sSLudGesSLudGe/ssludge-radio.git`, and optionally checks GitHub Pages.

**Install command (one time):**

```bash
chmod +x /Users/avery/Desktop/sSLudGe/ssludge-radio/tools/ssludge-checkpoint
ln -sf /Users/avery/Desktop/sSLudGe/ssludge-radio/tools/ssludge-checkpoint ~/.local/bin/ssludge-checkpoint
```

Override repo path with `SSLUDGE_ROOT`. Set `SSLUDGE_CHECKPOINT_VERIFY_PAGES=0` to skip the HTTP check.

## Analytics (GA4)

Measurement ID `G-4ENPWRG369` loads from `index.html`. While the page is open, a `site_open_duration` event fires about every 60 seconds with cumulative `elapsed_seconds` (wall-clock since load, including background tabs). A final event is sent on tab close or navigation away.

In Google Analytics 4:

1. **Reports → Engagement → Events** — open `site_open_duration`.
2. **Admin → Data display → Custom definitions → Create custom metric** — scope Event, parameter `elapsed_seconds`, so you can chart session length in explorations.
