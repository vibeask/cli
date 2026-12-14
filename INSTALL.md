# Install

`vibeask` is one binary with no runtime dependencies; no Go toolchain is
needed. Each release is signed with one SSH Ed25519 key. Check the
signature first, then the archive, then install.

You need OpenSSH 8.1 or newer for the signature check (`ssh -V`); macOS,
current Linux distributions and Windows 11 have it. With an older OpenSSH,
see "Without ssh-keygen -Y" below.

The release public key is at https://vibeask.io/cli/allowed_signers.txt and,
as the same bytes, in `allowed_signers` of https://github.com/vibeask/cli.
Its fingerprint is printed on https://vibeask.io/docs/cli and in the release
notes.

## Homebrew (macOS and Linux)

```bash
brew install vibeask/tap/vibeask
vibeask --version
```

The formula in https://github.com/vibeask/homebrew-tap installs this
release's binary for your machine. After an upgrade, macOS may ask once
whether `vibeask` may use its saved sign-in in the keychain: choose Always
Allow, or sign in again with `vibeask auth login`. Homebrew checks the download against the
SHA-256 in the formula, which each release writes from its signed
`SHA256SUMS`. Update with `brew upgrade vibeask`. To check the release
signature yourself, use the steps below instead.

## macOS and Linux

### 1. Download

```bash
version=0.3.0
os=darwin                 # or: linux
arch=arm64                # or: amd64
base="https://github.com/vibeask/cli/releases/download/v$version"
archive="vibeask_${version}_${os}_${arch}.tar.gz"
curl -fsSLO "$base/$archive"
curl -fsSLO "$base/SHA256SUMS"
curl -fsSLO "$base/SHA256SUMS.sig"
curl -fsSL -o allowed_signers https://vibeask.io/cli/allowed_signers.txt
```

### 2. Check the signature

```bash
ssh-keygen -Y verify -f allowed_signers -I vibeask-cli-release \
  -n vibeask-cli-release -s SHA256SUMS.sig < SHA256SUMS
```

It prints `Good "vibeask-cli-release" signature ... with ED25519 key
SHA256:...`. Compare that fingerprint with the one on
https://vibeask.io/docs/cli. Stop if the check fails or the fingerprint
differs.

### 3. Check the archive

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing     # macOS
sha256sum -c SHA256SUMS --ignore-missing         # Linux
```

The line for your archive must end in `OK`.

### 4. Install into ~/.local/bin

```bash
tar -xzf "$archive"
mkdir -p ~/.local/bin
install -m 0755 "vibeask_${version}_${os}_${arch}/vibeask" ~/.local/bin/vibeask
vibeask --version
```

If `vibeask` is not found, add `~/.local/bin` to `PATH` in your shell
profile (`~/.zshrc` for zsh, `~/.bashrc` for bash) and open a new terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

The archive unpacks into one `vibeask_<version>_<os>_<arch>/` directory.
The Agent Skill is compiled into the binary; nothing else needs to travel
with it.

macOS: `curl` downloads run as they are. An archive downloaded with a
browser is marked as downloaded, and macOS may refuse to open the binary
because it is not notarized by Apple. After the two checks above pass,
remove the mark with `xattr -d com.apple.quarantine ~/.local/bin/vibeask`.

## Windows (PowerShell)

```powershell
$version = "0.3.0"
$arch = "amd64"           # or: arm64
$base = "https://github.com/vibeask/cli/releases/download/v$version"
$archive = "vibeask_${version}_windows_${arch}.zip"
foreach ($name in @($archive, "SHA256SUMS", "SHA256SUMS.sig")) {
  Invoke-WebRequest -Uri "$base/$name" -OutFile $name
}
Invoke-WebRequest -Uri "https://vibeask.io/cli/allowed_signers.txt" -OutFile allowed_signers

# Check the signature (OpenSSH 8.1 or newer, included in Windows 11).
cmd /c "ssh-keygen -Y verify -f allowed_signers -I vibeask-cli-release -n vibeask-cli-release -s SHA256SUMS.sig < SHA256SUMS"

# Check the archive: the two values must be equal.
(Get-FileHash $archive -Algorithm SHA256).Hash.ToLower()
(Select-String -Path SHA256SUMS -Pattern $archive -SimpleMatch).Line.Split(" ")[0]

# Install into $HOME\bin and add it to the user PATH.
Expand-Archive $archive -DestinationPath .
New-Item -ItemType Directory -Force "$HOME\bin" | Out-Null
Copy-Item "vibeask_${version}_windows_${arch}\vibeask.exe" "$HOME\bin\vibeask.exe"
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$HOME\bin", "User")
```

Open a new terminal, then run `vibeask --version`.

## Without ssh-keygen -Y

With an OpenSSH older than 8.1 (for example the one in Windows 10), compare
the SHA-256 of `SHA256SUMS` with the value printed on
https://vibeask.io/docs/cli, then check the archive as above:

```bash
shasum -a 256 SHA256SUMS                     # macOS; Linux: sha256sum SHA256SUMS
```

```powershell
(Get-FileHash SHA256SUMS -Algorithm SHA256).Hash.ToLower()
```

The value comes from a different host than the download, but it is weaker
than the signature check. Prefer a current OpenSSH.

## The provenance

`PROVENANCE.intoto.json` records how the archives were built and names each
archive, `SHA256SUMS` and `SBOM.spdx.json` by SHA-256. Check its signature
the same way:

```bash
curl -fsSLO "$base/PROVENANCE.intoto.json"
curl -fsSLO "$base/PROVENANCE.intoto.json.sig"
ssh-keygen -Y verify -f allowed_signers -I vibeask-cli-release \
  -n vibeask-cli-release -s PROVENANCE.intoto.json.sig < PROVENANCE.intoto.json
```

## The API origin

A release build talks to `https://vibeask.io` by default; nothing needs to
be set. To use another VibeAsk (a local stack or a test deployment), set it
explicitly with `export VIBEASK_API_URL=<origin>` or pass `--api-url` on each
command. `vibeask version --json` shows the build's `default_api_origin`.

## Check the environment and install the Agent Skill

```bash
vibeask doctor --json
vibeask auth login
vibeask skills install <host> --user
```

`vibeask skills list` shows every host destination and its install state.

## Upgrade

Download and check the new archive as above, replace the binary, and run
`vibeask skills install <host> --user` again for each installed Skill.

## Uninstall

```bash
vibeask skills uninstall <host> --user
rm "$(command -v vibeask)"
```
