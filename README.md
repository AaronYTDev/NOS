# nos

A package manager for NixOS with a familiar command set. It installs user
packages through the Nix profile, so most installs finish in seconds instead of
running a full system rebuild.

## Install
(Notice: This contains rm -rf commands. If this makes you nervous, it is not required.)

```bash
cd ~/
git clone https://github.com/AaronYTDev/NOS.git
cd NOS
chmod +x nos-setup
./nos-setup
cd ~/
rm -rf NOS
```

The installer checks that you are on NixOS, tunes `/etc/nixos/nix.conf` (binary
caches, flakes, parallel builds), installs the `nos` command, and wires the
managed package module into `/etc/nixos/configuration.nix`.

Sudo asks for your password when it needs it. NOS does not save it.

Every write under `/etc/nixos` uses sudo on a temporary file, and
`configuration.nix` is backed up before it is changed.

## Usage

```bash
nos install firefox            # install a user package
nos install firefox git -y     # batch install without a prompt
nos remove firefox             # remove a package
nos purge firefox              # alias for remove
nos search <pattern>
nos list
nos show <pkg>
nos update                     # refresh flake inputs or channel
nos upgrade                    # upgrade installed user packages
nos rebuild                    # full nixos-rebuild switch
nos cache status|enable|clean
nos flake status|enable
nos unfree on|off|status
nos doctor                     # check the install environment
nos rollback                   # roll back the last NixOS generation
nos gc                         # garbage collect the store
nos export [file]              # export dotfiles and /etc/nixos
nos import <file.nos>          # restore from a .nos archive
```

`-y` / `--yes` skips confirmation prompts.

If an install fails, run `nos doctor`. It reports whether nix is available,
which nixpkgs source was found, whether the profile is readable, and whether the
binary cache and managed config exist.

## Package resolution

On modern flake-based NixOS the old root channel path does not exist. NOS
resolves nixpkgs in this order:

1. `$NOS_NIXPKGS`, if set
2. the `nixpkgs` flake registry entry
3. legacy channel paths
4. `github:NixOS/nixpkgs/nixos-unstable`

Flake references are validated before they are used. If the batch version query
cannot run, NOS still attempts the install and lets Nix report the real error.

## Prebuilt packages

Some common tools are downloaded as prebuilt release archives instead of being
built or fetched from nixpkgs. This is an internal fast path with the same
install and remove commands as any other package. If a release asset is
unavailable, NOS falls back to nixpkgs.

Downloads must use HTTPS and come from known hosts. Package names and archive
contents are validated before anything is written.

## Search

`nos search` evaluates attribute names first and only reads metadata for the
matches. This avoids the full package-set scan that makes `nix search` slow.

## State and removal

- `~/.config/nos/packages.list` records installed user packages.
- `nos remove` removes from the Nix profile first. If Nix refuses, the list is
  left unchanged so `nos list` stays in sync with the profile.
- Removal tries `nix profile remove <name>` and falls back to removing by index
  in descending order.

## Environment

| Variable | Default | Purpose |
|----------|---------|---------|
| `NOS_NIXPKGS` | auto-detected | nixpkgs flake ref or channel path |
| `NOS_STATE_DIR` | `~/.config/nos` | package list and cache |
| `NOS_NIXOS_ROOT` | `/etc/nixos` | NixOS config root |

## Backups

`nos export` skips credentials and browser profiles, including `~/.ssh`,
`~/.gnupg`, keyrings, cloud CLI config, and browser data. `nos import` checks
archive paths and saves replaced dotfiles to `~/.nos-import-backup-<timestamp>`
before restoring.

## Credits
aaronYTDev - Base, cool stuff
Madrinth - HEAVY Optimization

## License

MIT
