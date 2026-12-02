---
name: office
description: Opens the Pixel Agents office to watch the Orphex team work live. Use for "open the office", "office", "ofisi aç".
---

# Open the pixel office

The office must run from THIS folder: Pixel Agents shows the sessions of the folder its server
started in, and only one server runs per machine.

1. Show only this team: in `~/.pixel-agents/config.json`, if `standalone.watchAllSessions` is
   true, set it to false (keep every other key). Tell the user in one line that the office now
   shows only this team.
2. Reuse or restart: if `~/.pixel-agents/server.json` exists and its `pid` is alive, read that
   process's working directory (`lsof -a -p <pid> -d cwd -Fn`).
   - Same as the current folder → the office is already right: give the user
     `http://127.0.0.1:<port>/?token=<token>` from server.json and stop.
   - Different folder → tell the user an office from another folder is running and you are
     restarting it here, then `kill <pid>`.
3. Start it from the current folder in the background (Bash with run_in_background):
   `npx -y pixel-agents@1.6.0 --host 127.0.0.1 --port 3100 --no-terminal`
   Wait until the output prints the office URL (it contains a token).
4. Give the user the URL and tell them: the chief sits at a desk, and every agent it delegates
   to appears as its own character while it works. The office closes when this session ends.
