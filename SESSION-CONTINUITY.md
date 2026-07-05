# claude-box — session continuity (saved before a restart)

Compact snapshot so work resumes cleanly after this session ends. Written per
the "save context before rebuild/restart" rule.

## Repo / CI state
- Repo: https://github.com/defangdevs/claude-box (owner `defangdevs`, default branch `master`).
- `origin/master` == local HEAD == **`beb8d31`** (CI path-filter). **CI green.**
- Recent commits: `beb8d31` only run CI on build-relevant paths (Nix/lock/workflow;
  doc-only pushes now skip CI) → `90427ca` clarify unprivileged vs skip-permissions →
  `8da1a6d` bump actions/checkout v5 → `0e57572` migrate qcow2 off nixos-generators
  (native `system.build.images`) → `ca95974` CI + per-user `environment`.
- CI-watch note: watch runs in the FOREGROUND (`gh run watch --exit-status`), NOT
  backgrounded — backgrounding a streaming watch leaves stale "Running" ghost tasks in the UI.
- NOTE: the module pin used for the transition below is still `8da1a6d` (README-only
  commit doesn't change module behavior; bump to `90427ca` only if you want latest).

## UNCOMMITTED / UNPUSHED (must not lose)
- (none — README clarification committed+pushed as `90427ca`.)
- `TRANSITION-CONTEXT.md`, `SESSION-CONTINUITY.md` — untracked local scratch, intentionally
  NOT committed to the public template.

## Local env quirks (Bash tool subshells)
- `nix` and `git` are NOT reliably on PATH in tool subshells. Prefix commands with:
  `export PATH=/home/claude/.nix-profile/bin:/run/current-system/sw/bin:$PATH`
- `nix` needs: `--extra-experimental-features nix-command --extra-experimental-features flakes`.
- Git identity isn't configured globally; set per-commit via env to match existing author:
  `GIT_AUTHOR_NAME=defangdevs GIT_AUTHOR_EMAIL=defangdevs@users.noreply.github.com`
  (+ same `GIT_COMMITTER_*`). Do NOT edit git config.
- `gh` is authenticated (pushes as defangdevs). `awk`/`python3` not installed.
- After pushing, user wants CI **watched to completion** (`gh run watch <id> --exit-status`).

## Active work: transition our live box onto the module (two-phase)
The live box `/etc/nixos/configuration.nix` (owned defang:users 644 — Claude CANNOT
write it; user applies edits; rebuild needs root). Pin the module at rev **`8da1a6d`**.

Tasks in tracker: **#17→#18→#19 (Phase 1, do first)**, then **#14→#15→#16 (Phase 2, blocked by #19)**.

### PHASE 1 — validate with a throwaway 2nd user (NON-destructive; this session survives)
User applies to configuration.nix (ADDITIVE, remove nothing):
1. In `imports = [ … ]` — use fetchTarball, NOT fetchGit. (fetchGit shells out to the
   `git` binary, which root lacks during `sudo nixos-rebuild switch` → "executing 'git':
   No such file or directory". fetchTarball uses Nix's built-in downloader, no git needed.)
   ```nix
   (let
     claude-box = builtins.fetchTarball {
       url = "https://github.com/defangdevs/claude-box/archive/beb8d317a0ad0c61cbb90ec80f680eea51e5657d.tar.gz";
       sha256 = "0nsi906jhs8l5ghfmk63s6f0v5wycdc373f7p95l3scdgm4hy93a";
     };
   in claude-box + "/modules/claude-box.nix")
   ```
   (rev beb8d31; recompute sha via `nix-prefetch-url --unpack <tarball-url>` if bumping.)
2. Top-level block:
   ```nix
   services.claude-box = {
     enable = true;
     users.agent = { environment = { TERM = "xterm-256color"; }; };
   };
   ```
Then `sudo nixos-rebuild switch` — SAFE: only creates `agent` acct + `claude-box-agent.service`;
does NOT restart `claude.service`, so THIS session lives. Verify:
`systemctl status claude-box-agent` then `sudo -u agent tmux -L claude-box attach -t main`
(complete one-time OAuth). **Watch for:** module omits `XDG_RUNTIME_DIR`/linger that our
bespoke claude.service set; expected fine for a system service, but if claude misbehaves add
`XDG_RUNTIME_DIR=/run/user/<uid>` via `users.agent.environment` (+ maybe linger).
Existing uids: defang 1000, kiosk 1002, llunesu 1003, claude 1004 → `agent` likely 1005.

### PHASE 2 — migrate the primary `claude` user (SESSION-DROPPING; Phase 1 PASSED 2026-07-03)
Rebuild stops the old `claude.service`; its ExecStop `tmux -L claude kill-session -t claude`
kills THIS session. Phase-1 proved the module runs claude WITHOUT XDG_RUNTIME_DIR/linger, but
we KEEP them for `claude` to preserve parity (low risk). Module import already in the file.

EDIT 1 — replace the existing `services.claude-box` block (currently agent-only) with:
```nix
services.claude-box = {
  enable = true;
  users.agent = {
    environment = { TERM = "xterm-256color"; };
  };
  users.claude = {
    extraGroups = [ "caddy" ];
    environment = {
      TERM = "xterm-256color";
      XDG_RUNTIME_DIR = "/run/user/1004";
    };
    environmentFiles = [ "-/home/claude/.config/gh/token" ];
  };
  sudoAllowlist = [
    "/run/current-system/sw/bin/systemctl reload caddy.service"
    "/run/current-system/sw/bin/systemctl restart caddy.service"
  ];
  extraPackages = with pkgs; [ git ];
};
```
DELETE these four bespoke blocks (they're superseded / now dead):
- `users.users.claude = { … };` (the "Unprivileged account used to run Claude Code" block)
- `systemd.services.claude = { … };` (the whole tmux/idle-inhibit unit)
- `security.polkit.extraConfig = '' … '';` (claude sleep/idle inhibit rule — dead: sleep
  disabled globally + module drops systemd-inhibit)
- `security.sudo.extraRules = [{ users = [ "claude" ]; … }];` (replaced by sudoAllowlist)
KEEP: `nixpkgs.config.allowUnfree = true;` and the linger tmpfiles rule
`systemd.tmpfiles.rules = [ "f /var/lib/systemd/linger/claude 0644 root root - -" ];`
(list-type option; merges fine with the module's tokenDir rule). claude keeps uid 1004
(NixOS persists uid by username), so /run/user/1004 stays valid. GH token stays at
/home/claude/.config/gh/token — not moved.

Then `sudo nixos-rebuild switch` (SESSION DIES HERE).
Reconnect: `sudo -u claude tmux -L claude-box attach -t main`
(new socket `-L claude-box`, session `main` — NOT old `-L claude`/`claude`).
Rollback: `sudo nixos-rebuild switch --rollback`. See also `TRANSITION-CONTEXT.md`.

## Open thread: "1-click launch" to AWS / Hetzner (INVESTIGATION DONE, awaiting user decision)
Findings & recommendation delivered; **no build started.** Summary:
- Flake already emits an AWS-native image: `system.build.images.amazon` (evaluates OK).
- **AWS (browser 1-click):** CloudFormation "Launch Stack" URL. Stock **official NixOS AMIs**
  (published weekly to all regions, owner `427812963091`) + `amazon-init` reads EC2 **user-data
  as a NixOS config** → hand it a config importing the claude-box module. No image to host.
  Wrinkle: NixOS publishes no stable AMI id / SSM param (ids expire ~90d) → template needs a
  CI-refreshed region→AMI Mappings block OR a small Lambda `DescribeImages` custom resource
  (that's most of the effort). Also `amazon-init` re-applies user-data every boot unless
  `systemd.services.amazon-init.enable=false` after first boot.
- **Spot:** opt-in param + warning (interruption kills the session); don't default.
- **Bake our own AMIs:** overkill for a template repo; skip unless demand.
- **Hetzner:** no CFN/marketplace image; use **nixos-anywhere** (kexec→disko→install flake),
  one command after `hcloud server create`. Cheaper (~€4/mo CX22), no spot needed. Requires
  adding a `disko` layout + `hetzner` nixosConfiguration to the flake.
- **My recommendation:** do BOTH, Hetzner first (least effort, reusable disko groundwork),
  AWS CFN button second (nicer UX, more effort due to AMI lookup). Tradeoff: AWS = nicer
  1-click but costlier to build+run; Hetzner = cheaper+simpler but one-command-in-terminal.
- **Next:** user to pick — start Hetzner path, prototype AWS CFN template, or hold.

## Confirmations still open (non-blocking)
- LICENSE holder: "Copyright (c) 2026 Defang" — confirm vs "Lio Lunesu".
- Default branch `master`; offered rename to `main`.
