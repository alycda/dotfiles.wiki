# Troubleshooting Rebuilds

Recovery guide for when `just rebuild` / `darwin-rebuild switch` fails partway through and leaves the machine in a weird state. Symptom-first: find the error you're seeing, follow the steps.

> **Golden command:** `sudo /run/current-system/activate` — re-runs the full activation of the **already-built** current generation. It's idempotent, needs no evaluation and no working nix daemon to start, and repairs launchd services *before* the home-manager step. When activation died halfway, this finishes the job. Run it in a real terminal (sudo needs a TTY — it will fail inside agent/CI shells).

---

## `error: cannot connect to socket at '/nix/var/nix/daemon-socket/socket': Connection refused`

**What you'll see:** the rebuild gets through homebrew, prints `Activating home-manager configuration for <user>`, then dies with the socket error. After that, *every* nix command fails the same way.

**Why it happens:** during activation, nix-darwin boots the old `nix-daemon` launchd service out and installs the new one. If activation dies in that window, you're left with **no daemon running and no plist** in `/Library/LaunchDaemons/` — and since re-running the rebuild needs the daemon to evaluate, the failure looks self-locking. It isn't.

**Fix:**

```sh
sudo /run/current-system/activate
```

The launchd step re-copies `org.nixos.nix-daemon.plist` from the built generation and bootstraps it, then the rest of the activation (home-manager included) completes normally.

**If that somehow fails**, do the launchd step by hand and then re-run the rebuild:

```sh
sudo cp /run/current-system/Library/LaunchDaemons/org.nixos.nix-daemon.plist /Library/LaunchDaemons/
sudo launchctl bootstrap system /Library/LaunchDaemons/org.nixos.nix-daemon.plist
```

**Verify you're healthy again:**

```sh
nix store info                          # should print "Store URL: daemon" + a version, no error
pgrep -fl nix-daemon                    # should show a pid
launchctl print system/org.nixos.nix-daemon | grep -E 'state|pid'   # state = running
```

*(Seen for real: 2026-08-27, after a zap-sweep rebuild. The whole recovery was the one `activate` command.)*

---

## Quick daemon diagnostics

When nix commands misbehave and you're not sure why:

```sh
pgrep -fl nix-daemon                                  # is it running at all?
ls -la /nix/var/nix/daemon-socket/                    # does the socket exist?
ls /Library/LaunchDaemons/ | grep -i nix              # is the plist installed?
launchctl print system/org.nixos.nix-daemon           # what does launchd think?
```

Decision table:

| Daemon process | Plist in `/Library/LaunchDaemons/` | Do this |
|---|---|---|
| running | present | daemon is fine — the problem is elsewhere |
| not running | present | `sudo launchctl kickstart -k system/org.nixos.nix-daemon` |
| not running | **missing** | `sudo /run/current-system/activate` (the case above) |

---

## Rolling back a bad generation

List what exists, then switch:

```sh
just darwin-generations            # darwin-rebuild --list-generations (needs sudo)
just rollback-to <N>               # darwin-rebuild --switch-generation <N>
```

Or activate any old generation directly — same mechanism as the golden command, pointed at a different closure:

```sh
ls -lt /nix/var/nix/profiles/      # system-<N>-link entries
sudo /nix/var/nix/profiles/system-<N>-link/activate
```

⚠️ Rolling back re-runs the homebrew step **with the old generation's package set** — with `cleanup = "zap"` that will also *remove* brews/casks the newer generation added.

---

## Before you rebuild: know what the zap will sweep

`homebrew.onActivation.cleanup = "zap"` uninstalls every tap, formula, and cask **not declared in the revision you're building from** — not the revision in your editor, and not what some other worktree has. If your `homebrew.nix` changes haven't landed on the branch/commit the rebuild consumes, they don't protect anything.

To see exactly what package set a *built* generation will enforce, read its Brewfile:

```sh
BF=$(grep -o '/nix/store/[a-z0-9]*-Brewfile' /run/current-system/activate | head -1)
cat "$BF"
```

*(Learned the hard way: a 2026-08-27 rebuild ran from a revision missing the survival-set commit and zapped `openjdk@17`, `go`, `git-lfs`, the messense cross-toolchains, and the Warp cask along with the intended targets. `brew install`-ing anything back by hand only lasts until the next rebuild — land it in `homebrew.nix` first.)*

---

## `sudo: a terminal is required to read the password`

You ran a sudo-needing command from a shell with no TTY — an agent session (Claude Code `!` passthrough), a hook, or CI. Nothing is broken. Open a normal terminal tab and run the command there.
