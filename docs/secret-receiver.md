# Receive a secret from a browser

`skram-vault secret receive` lets a web page you are signed in to store its token as a dev secret on this machine. The token travels over your tailnet, so you never paste it into a terminal. It runs on one machine, takes `POST /secret` with `{"name", "value"}`, and stores only the names you list. It never reads or lists a secret. There is no MCP tool for it.

It listens on `127.0.0.1` only, and `tailscale serve` publishes that port inside your tailnet. A value is stored only when all three of these hold:

1. The request came in through `tailscale serve`. Nothing on the network can reach the port any other way.
2. The `Tailscale-User-Login` header, which `tailscale serve` adds, is the one login you configured. Another person's device is refused, and so is a tagged device, which gets no header.
3. The value proves itself. The receiver calls the name's verifier URL with the value as a bearer token, and the answer must list the entitlement you set.

The list of allowed origins only tells a browser which pages may read the answer. It is not authentication.

## Configure it

Add `receive:` to the [`secrets:` block](secrets.md#the-secrets-block) of `~/.config/skram/config.yaml`:

```yaml
secrets:
  receive:
    port: 8377                          # on 127.0.0.1
    login: you@example.com              # your tailnet login
    origins: [https://app.example.com]  # pages that may post
    names:
      my-app/ADMIN_BEARER:
        url: https://api.example.com/api/me
        entitlement: role:platform-admin
```

All of these keys are required. `secret receive` refuses to start on a missing or malformed one and names it. The other commands are not affected.

- Each origin is `scheme://host[:port]` exactly as the browser sends it: lower case, no default port, no trailing slash, no wildcard.
- A verifier `url` is `https`, or `http` on a loopback host. It is called with `GET` and `Authorization: Bearer <value>`, redirects are not followed, and it has 10 seconds. It must answer 200 with JSON whose `entitlements` array of strings holds the `entitlement`, in at most 64 KB.
- Each name's namespace must be one this machine subscribes to (`vault.namespaces`), with a provider that can write. A `command` provider with no `set:`, or a namespace under `production:`, stops the start.

Restart the receiver after a change. To try it in a terminal, run it and stop it with Ctrl-C:

```bash
skram-vault secret receive
```

## Keep it running on macOS

Save this as `~/Library/LaunchAgents/com.example.skram-vault-receive.plist`. Replace `HOME_DIR` with your home directory, which `launchd` does not expand from `~`, and the program path with the one `command -v skram-vault` prints:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.example.skram-vault-receive</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/bin/skram-vault</string>
    <string>secret</string>
    <string>receive</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
  </dict>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
  <key>StandardErrorPath</key>
  <string>HOME_DIR/Library/Logs/skram-vault-receive.log</string>
</dict>
</plist>
```

`launchd` starts programs with a bare `PATH`. Put in it every directory that holds a program your `command` provider runs, or storing fails. If you set `XDG_CONFIG_HOME` or `XDG_STATE_HOME` in your shell, add them here too.

Load it, and unload it:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.skram-vault-receive.plist
launchctl bootout gui/$(id -u)/com.example.skram-vault-receive
```

The log gets one line per request: method, path, status, the name when it is on your list, and whether the login matched. It holds no value. If the receiver cannot start, the reason is there and `launchd` keeps retrying.

## Publish it on your tailnet

Give the receiver an HTTPS port of its own:

```bash
tailscale serve --bg --https=8443 http://127.0.0.1:8377
tailscale serve status
```

With the Mac app, the program is `/Applications/Tailscale.app/Contents/MacOS/Tailscale`. To take the port down again, run `tailscale serve --https=8443 off`.

Never use `tailscale funnel` for this port: Funnel puts it on the public internet.

A page then posts to `https://<machine>.<tailnet>.ts.net:8443/secret`, with `Content-Type: application/json` and no credentials. If the page sends a Content-Security-Policy, its `connect-src` must allow that origin.

## Check it

From another of your devices, post a name that is not on your list. It stores nothing:

```bash
curl -si https://studio.example.ts.net:8443/secret \
  -H 'Content-Type: application/json' \
  -d '{"name":"my-app/NOT_LISTED","value":"x"}'
```

A 403 that says the name is not on the list means the request arrived and your login matched. A 403 that says the login may not post means `login:` differs from the login Tailscale sends, or the device is tagged.

A stored secret answers 200 with `{"name", "expires", "stored"}`. `expires` comes from a JWT's `exp` and is left out for any other value. Errors answer `{"error"}`:

| Status | Meaning |
| --- | --- |
| 400 | The body is not the JSON above, or the value cannot be a bearer token. |
| 403 | Wrong login, a name not on the list, or a value without the entitlement. |
| 404, 405 | Only `POST /secret` is served. |
| 413 | The body is over 16 KB. |
| 415 | The content type is not `application/json`. |
| 429 | More than 10 posts in a minute, counted over everyone. `Retry-After` says when to try again. |
| 500 | The provider did not store it. |
| 502 | The verifier cannot be reached, or did not give a usable answer. |

A 500 names the provider and leaves out what the provider printed, because that can hold a value. To see the provider's own error, run `skram-vault secret set <namespace>/<NAME>` by hand on the receiving machine.

## What the browser asks

Chrome and Firefox treat a tailnet address as your local network and ask, once per site, whether the page may reach it. Safari appears not to ask. The receiver cannot switch the prompt off. A browser that uses its own secure DNS may not resolve the tailnet name.

Neither the prompts nor the DNS behavior has been tested with this receiver in a real browser.

## The risk that remains

A program already running on the receiving machine can reach the port directly and write the login header itself. It still needs a value the verifier accepts, so the most it can do is replace your stored secret with another valid one. It can also use up the 10 posts a minute.
