---
name: office
description: Opens the Pixel Agents office to watch the Orphex team work live. Use for "open the office", "office", "ofisi aç".
---

# Open the pixel office

1. Check whether it is already running: `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:3100`.
   200 → skip to step 3.
2. Start it in the background (Bash with run_in_background):
   `npx -y pixel-agents@1.6.0 --host 127.0.0.1 --port 3100`
   Wait until the output prints the office URL (it contains a token).
3. Give the user the URL and tell them: the chief sits at a desk, and every agent it delegates to
   appears as its own character while it works. The office closes when this session ends.
