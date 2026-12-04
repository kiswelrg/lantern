# lantern

Serve repository docs and small web apps on your LAN. Actions performed through lantern run directly on your machine so do not expose it to untrusted users!

## Setup

Requires Linux with systemd, Caddy 2.8 or newer, and `uv`. Lantern runs its own Caddy instance and uses admin port `2019` by default.

```bash
bin/lantern install
```

Open `http://<host>:8080/` to see what's hosted.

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
systemctl --user enable --now lantern-app@my-tool
lantern check my-tool
```

Open `/my-tool/` on Lantern. Use relative URLs so the app works under that path.

See the [example app](apps/_example-app/README.md) and [app guide](skill/apps.md) for routing, proxies, and tunnels.

## Edit a site's README

Open a site's `README.md` and use **Edit** to make changes or **History** to review them. Anyone who can reach Lantern can edit the original file.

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
  reload                   validate the Caddyfile, then reload Caddy
  doctor                   check caddy, service, port, links and apps
  install [--port N]       install/refresh the systemd user units, link ~/.local/bin/lantern and
                           the Claude skill, start lantern

An app (not a proxy) runs as the systemd user unit lantern-app@<name>:
  systemctl --user restart lantern-app@<name>     restart it, e.g. after editing its config
  journalctl --user -u lantern-app@<name> -n 50   its recent log
```

See the [maintainer notes](CLAUDE.md) for internals and tests.
