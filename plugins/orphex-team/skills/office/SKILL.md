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
   `npx -y --package=https://github.com/enessgunduz/pixel-agents/releases/download/v1.6.0-roster.1/pixel-agents-1.6.0-roster.1.tgz pixel-agents --host 127.0.0.1 --port 3100 --no-terminal`
   (a Pixel Agents build that seats every `.claude/agents` sub-agent at its own desk)
   Wait until the output prints the office URL (it contains a token).
4. Give the user the URL and tell them: every agent of the team sits at its own desk, and the
   one the chief hands work to starts working there. The office closes when this session ends.
