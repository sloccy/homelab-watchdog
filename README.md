# homelab-watchdog

Messages me on Telegram when my homelab VM stops sending a heartbeat. This repo is public only
because public repos get unlimited GitHub Actions minutes; there is nothing sensitive in it. The
heartbeat is a Unix time in a release called `heartbeat`, written by the VM every 5 minutes, and the
Telegram bot details are repo secrets.

The workflow is published from `watchdog/` in my homelab repo (`sloccy/Homelab-Stacks`, private):
edit it there, not here.

One message when the heartbeat goes stale and one when it comes back. The release
`watchdog-alerted` remembers an alert is outstanding.
