# lantern

Serve repository docs and small web apps on your LAN. Actions performed through lantern run directly on your machine so do not expose it to untrusted users!

## Setup

Requires Linux with systemd or macOS, plus Caddy 2.8 or newer and `uv` (macOS: `brew install caddy uv`). Lantern runs its own Caddy instance and uses admin port `2019` by default.

```bash
bin/lantern install              # or: install --port 8088, when 8080 is taken
```

Open `http://<host>:8080/` to see what's hosted.

On macOS lantern runs as LaunchAgents: it starts when you log in and stops when you log out. Logs are in `~/Library/Logs/lantern/` and aren't rotated. macOS keeps background programs out of `~/Documents`, `~/Desktop` and `~/Downloads`, so serve folders from elsewhere.

## Publish docs

```bash
lantern add-site deploy-notes ~/Projects/some-repo/docs --dry-run
lantern add-site deploy-notes ~/Projects/some-repo/docs
lantern check deploy-notes
```

Open `/deploy-notes/` on Lantern. Link only the folder you intend to share on the LAN.

`lantern new-site <name>` creates a blank site in the sibling `lantern-content` repo by default.

See the [example site](sites/_example/README.md) for Markdown, frontmatter, and styles.

## Publish an app

```bash
lantern add-app my-tool
# Edit apps/my-tool/run.sh to start your app on 127.0.0.1:$PORT
lantern start my-tool
lantern check my-tool
```

Open `/my-tool/` on Lantern. Use relative URLs so the app works under that path.

See the [example app](apps/_example-app/README.md) and [app guide](skill/apps.md) for routing, proxies, and tunnels.

## Link to a section

On any Markdown page, hover over a heading and click the `#` beside it: the link to that section is copied (on a touch screen the `#` is always there). Renaming the heading breaks links to it.

For a spot between headings, select some text in Chrome or Edge, right-click and choose **Copy link to highlight**. That link works until the text changes.

## Edit a site's README

Open a site's `README.md` and use **Edit** to make changes or **History** to review them. Anyone who can reach Lantern can edit the original file.

**Visitors** lists the IP addresses that opened the README in a browser over the last 90 days, and when. Everyone who can open the page can see it. Repeat opens from one IP within 30 minutes count once.

## Command reference

Output of `lantern help`.

```text
usage: lantern <command> [args]

  add-site <name> <path> [--dry-run] [--whole-repo]
                           serve <path> at /<name>/ (creates a symlink in sites/);
                           lists what becomes readable; refuses a repo root unless --whole-repo
  new-site <name> [dir]    create <dir> (default: content repo pages/<name>) with a stub README, serve it
  rm-site <name>           remove a site (the symlink only)
  add-app <name> [port] [--keep-prefix | --own-port]
                           scaffold apps/<name>/ with the next free port; --keep-prefix for apps
                           that serve under /<name>/ themselves (Streamlit, marimo, Dash, …);
                           --own-port serves the app at the root of its own LAN port (8201-8299)
                           instead, for apps with absolute URLs (device UIs, vendor dashboards)
  add-tunnel <name> <ssh-host> <host:port> [--keep-prefix | --own-port]
                           an app whose run.sh is an ssh tunnel to <host:port> as <ssh-host>
                           sees it (user@host, ssh://user@host:port or a ~/.ssh/config alias)
  add-proxy <name> <host:port> [--keep-prefix | --own-port]
                           proxy a plain-HTTP service lantern doesn't start: one elsewhere, or
                           one already running here (127.0.0.1:<port>); no unit
  rm-app <name> [--force]  stop and disable the app's unit, remove apps/<name>/
  check <name>[/<page>]    live check of a site or app, or one page of it: answers, Markdown
                           renders, same-origin links on it resolve
  list                     sites (-> targets) and apps (port, status, tunnel/proxy, own port)
  content                  print the content repo path (creates it on first use)
  start | stop | restart [<app>]
                           an app's unit, or lantern itself; started units come back at login
  logs [<app>] [-f]        its last 50 log lines; -f follows
  reload                   validate the Caddyfile, then reload Caddy
  doctor                   check caddy, service, port, links and apps
  install [--port N]       install/refresh lantern's units, link ~/.local/bin/lantern and the
                           Claude skill, start lantern

An app (not a proxy) runs as the unit lantern-app@<name>: a systemd user unit on Linux, a
LaunchAgent on macOS.
```

See the [maintainer notes](CLAUDE.md) for internals and tests.
