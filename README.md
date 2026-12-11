# Hermes HQ

Hermes HQ is an iPhone app for [Hermes](https://hermes-agent.nousresearch.com/). This repository holds the small tool
that lets Hermes HQ reach the computer running Hermes **from anywhere**. You sign in with your Nous account, and your
phone doesn't need Tailscale or a VPN.

## Set it up

**Easiest: let Hermes do it.** In Hermes HQ, tap **Get Started** and send your Hermes the message the app gives you
(Telegram, Discord, the Hermes app or its terminal all work). Hermes runs this setup on its own computer with
`--agent`, which never waits on a prompt: anything only you can do, like signing in to Nous or allowing Funnel, comes
back to you as a link or one short instruction. When it's done, Hermes sends you an address to paste into Hermes HQ;
then tap **Sign in with Nous**.

To run it yourself instead:

It works on a Mac or on Linux: a server, a VPS or a box at home, at its own terminal or over SSH. (For Hermes on
Windows, open Hermes HQ, tap **Get Started** and choose **On Windows**: it uses Tailscale on your phone instead.)

On the computer where Hermes runs, open a terminal (on a Mac: press ⌘ Space, type Terminal, press Return) and paste:

```sh
curl -fsSL https://raw.githubusercontent.com/mrcharlesiv/hermes-hq/main/connect.sh | sh
```

It checks what's needed and does it for you. If Hermes isn't running, it starts it in the background, and again
whenever you log in or the computer starts. It only stops when you have to do something:

1. **Sign in to Nous** in your browser, if Hermes on this computer isn't signed in already. On a computer without a
   screen it shows a link and a code: open the link in any browser, even your phone's.
2. **Install Tailscale on this computer and sign in.** Not on your phone. Tailscale gives the computer a secure
   public address. On Linux it installs Tailscale for you (just for your account if you have no admin rights, so no
   password); you only open its sign-in link.
3. **Turn on MagicDNS and HTTPS Certificates** in Tailscale's admin page. It gives you the link.
4. **Click Allow** if Tailscale asks you to allow Funnel, its public-address feature, for this computer.
5. **On Linux, maybe your password once (sudo)**, if the system asks: so Hermes and the gatekeeper keep running after
   you log out, and, if Tailscale was already installed, so your account may manage it.

When it's done, it shows a **QR code**. Point your iPhone's Camera at it and tap **Open in Hermes HQ**. Hermes HQ
opens with your computer's address filled in. Tap **Sign in with Nous**, and you're connected.

It also adds two themes to the Hermes desktop app: **Hermes HQ** (the iPhone app's look: iOS colours, blue message
bubbles and round shapes) and **Nous High Contrast** (Nous with clearer lines and text, and your messages outlined in
blue), both in light and dark. It doesn't switch your theme. To use one, open Settings › Appearance › Theme in the
desktop app and pick it. (Hermes HQ can also add them from the phone: Settings › Appearance › Theme › Hermes HQ Theme
for Desktop.)

**Hermes app on a computer that connects to Hermes somewhere else** (a laptop using the Hermes on your desktop or
server)? Its themes live on the laptop, so setup and the phone can't reach them. Add it from the Hermes app on that
laptop: **Settings (the gear) › Plugins › Manage plugins › Install from Git**, paste
`https://github.com/mrcharlesiv/hermes-hq/tree/main/desktop-plugin/hermes-hq-theme`, and install. Then pick **Hermes
HQ** in Settings › Appearance › Theme.

The themes keep themselves up to date: each time the desktop app starts, they check here for a newer look
(`desktop-plugin/hermes-hq-theme/latest.json`) and switch to it. Offline, they keep the last look they got.

You can run the same command again at any time. If everything is already set up, it changes nothing. Keep the
computer on (and a Mac awake): your iPhone can reach Hermes only while it is.

**Updating.** Run the same command again. When a newer gatekeeper is out, it replaces only the gatekeeper and restarts
it; the address drops for a second or two. The Nous accounts you allowed, your public address and your sign-ins stay
as they are. The gatekeeper from October 2026 on compresses chat lists and transcripts, so Hermes HQ loads them several
times faster on a cellular connection.

**Set up before the app was called Hermes HQ?** Run the command again. It moves your setup over to the new names and
keeps the Nous accounts you allowed, your public address and your sign-ins. The address drops for a second or two
while the new gatekeeper takes over from the old one.

## Already use Tailscale on your phone? Keep it off the internet

If your iPhone already runs Tailscale (say, always on, or with an exit node into your home network) and you'd rather
not put the computer on the internet at all, add `--private`:

```sh
curl -fsSL https://raw.githubusercontent.com/mrcharlesiv/hermes-hq/main/connect.sh | sh -s -- --private
```

It's the same setup, with one difference: the address is shared with Tailscale Serve instead of Funnel, so only
devices on your own Tailscale network can reach it, and nothing on the internet can. Sign this computer in to Tailscale
with the same account as your phone. Sign in with Nous works the same way, because the sign-in happens in your phone's
browser, which is on your Tailscale network. Leave Tailscale connected on the phone: away from it, Hermes HQ can't
reach the computer. In Hermes HQ, turn on **This iPhone already uses Tailscale** on the first setup screen and the app
gives you this command (or the message for Hermes, with `--private` in it).

Running the command again keeps the address private; there's no need to repeat `--private`. To switch to the public
address later, run it with `--public`. A computer set up with the public address switches to private the same way:
run it again with `--private`, and the public address is closed.

## Turn it off

```sh
curl -fsSL https://raw.githubusercontent.com/mrcharlesiv/hermes-hq/main/connect.sh | sh -s -- off
```

That closes the address (public or private), stops the gatekeeper, and stops Hermes running in the background if this setup
started it. Check what's on with `sh -s -- status`. For an agent (or a script), add `--agent`: each run ends in DONE
with the address, or a NEXT STEP (exit code 3) saying what to do before running it again. To see what setup
would change without changing anything, use `sh -s -- --dry-run`.

## What it does, and why it's safe

- **Only your Nous account gets in.** A small gatekeeper (`connect/hermes-hq-edge.mjs`) runs on your computer, in
  front of Hermes. It lets in only the Nous account that Hermes on this computer is signed in to. Anyone else who
  finds the address gets nothing: not your chats, files or settings, and they can't run tools.
- **No password on the internet.** If Hermes also has a username and password sign-in, the gatekeeper keeps it off
  the public address.
- **Hermes still checks every request itself.** The gatekeeper only narrows what reaches Hermes.
- **Your chats go only to your computer.** Nous handles the sign-in; your messages never pass through Nous.
- **Nothing secret is written to logs**, and Hermes HQ keeps your session in the iPhone's Keychain.
- **Smaller on cellular.** The gatekeeper compresses Hermes's answers (JSON and text) for Hermes HQ, which asks for
  that itself. Live streams, pictures and audio pass through as Hermes sends them.

Requirements: a Mac, or Linux (with systemd, or in a container without systemd), with Hermes installed; a free Nous
account; and a free Tailscale account for that computer. Your phone needs only Hermes HQ (and Tailscale too, with
`--private`).

## Running in a container without systemd

On Linux without systemd (such as a Docker or cloud container), setup automatically runs Hermes (if not already
running), the gatekeeper, and userspace Tailscale as plain detached background processes tracked in
`~/.config/hermes-hq-edge/jobs/` (you can also opt in with `--no-systemd`). Because there is no init manager to
restart them, run the setup command again if the container restarts; `status` and `off` work the same way.

## Files

- `connect.sh` downloads `connect/` into `~/.config/hermes-hq-edge/connect` and runs it with Node (the Node that
  Hermes includes works).
- `connect/hermes-hq-connect.mjs` is the setup command: `setup` (the default), `status`, `off`, `--dry-run`,
  `--private`, `--public`, `--no-systemd`.
- `connect/hermes-hq-edge.mjs` is the gatekeeper. It runs as the `com.hermes-hq.edge` LaunchAgent on a Mac, the
  `hermes-hq-edge.service` systemd user service on Linux, or a detached background process on Linux without systemd,
  and listens only on this computer. (Mac setups from before the rename used `com.dispatch.edge` and
  `~/.config/dispatch-edge`; setup moves them over and leaves the old folder in place.)
- If no Hermes backend is running, setup starts `hermes serve` as the `com.hermes-hq.hermes` LaunchAgent, the
  `hermes-hq-hermes.service` user service on Linux, or a detached background process when systemd is absent: Hermes's
  own command and arguments, so `hermes update` restarts it. Its log is `~/.config/hermes-hq-edge/hermes.log`. Setup
  asks Hermes where its own folder is (`hermes config path`: a profile's, `HERMES_HOME`, or `~/.hermes`) and reads
  Hermes's Nous sign-in there.
- On Linux without Tailscale and without admin rights (or without systemd), setup installs Tailscale's own build for
  your account alone in `~/.config/hermes-hq-edge/tailscale` (checked against Tailscale's published checksum) and runs
  it as `hermes-hq-tailscale.service` (or a detached background process without systemd), with userspace networking:
  no root, no `/dev/net/tun`, no password. `off` stops it.
- `connect/qr.mjs` draws the QR code in the terminal.
- `connect/test/` holds the tests: `node --test connect/test/*.test.mjs`.

MIT licensed.
