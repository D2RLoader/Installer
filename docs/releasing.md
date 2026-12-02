# Releasing

This page is for the maintainer. It describes how a D2RLoader release reaches players. The installer itself does not change for each release. It reads a manifest from the website, and the manifest lists the files of the newest D2RLoader.

The website has its own steps (the download page with the version and the hash, and a check of the live files). They are in the website project.

## Publish a release

1. Build D2RLoader. Its build writes the release ZIP `D2RLoader-<version>.zip` and the file `D2RLoader-<version>.zip.sha256`.
2. Drag the ZIP onto `publish-release.cmd`. It asks where to publish: the test folder or the live site. It shows the files and waits until you type `yes`. Then it uploads the ZIP and the four files, and `manifest.json` last. At the end it downloads every public file and checks its size and SHA-256 hash. Do the test folder first (see below). Then do the live site.
3. When the installer code changed, release the installer on the release page (see [Release the installer](#release-the-installer)).

`make-release.cmd` does only the first half of step 2. It writes `manifest.json` and the files into `out\release` and uploads nothing. Use it to look at the result, or to upload by hand. It checks the ZIP against the `.sha256` file, and it stops with an error if the release breaks a rule of [manifest.md](manifest.md).

## Settings for the upload

Copy `publish.env.example` to `publish.env`. The file is not committed. It holds only the name of the SSH target (a `Host` entry in `~/.ssh/config`), the folder on the server, and the public address of that folder. No key and no password are in the project. The scripts use the `ssh` and `scp` programs from your PATH, so test your login first with `ssh <your SSH target> true`. If the key has a passphrase, load it into the ssh-agent (`ssh-add`), or you must type it for each connection.

How the upload keeps the live site safe:

- Each file goes into a temporary folder on the server first, and then moves into place, so nobody gets a half-written file. The temporary folder is removed after an error too.
- `manifest.json` moves last, after the ZIP and the four files.
- The script sets the permissions that the web server needs (files 644, folders 755).
- A preview version (for example `1.4.0-beta-preview.1`) goes only to the test folder, unless you give `--allow-preview` in a terminal.
- If a public file is wrong after the upload, the script says which one and stops.

## Test a release before it goes live

Choose the test folder in `publish-release.cmd`. The files go to the `test` folder of the server (`https://d2rloader.net/download/test/`), without the ZIP. Then build an installer that reads the test manifest, and click through it:

```
.\build-installer.cmd https://d2rloader.net/download/test/manifest.json
```

This makes `out\D2RLoader-Installer-staging.exe`. It never replaces the real installer. Remove the files in the test folder afterwards.

## Release the installer

The release page of the website (`https://admin.d2rloader.net/releases`, section "Installer") publishes the installer. It makes the GitHub release in `D2RLoader/Installer` with the signed installer, checks the public file, and then switches the download page to it. So the GitHub release and the download page have the same signed file. GitHub Actions only builds and tests.

1. Set `InstallerVersion` in `src/installer.iss`. Commit, push `main`, and wait for a green build.
2. Build the signed installer in the same checkout, without uncommitted changes: `build-installer.cmd`. It prints the product version, for example `0.2.0+5f1c2ab3d4e5`. That is the version and the first 12 characters of the Git commit.
3. On the release page, choose `out\D2RLoader-Installer.exe`. The page shows the version, the commit, and the signer. Write the notes: what changed for the player. Then publish, and follow the steps of the run on the page.

The page refuses these files before anything goes to GitHub:

- A staging build (`D2RLoader-Installer-staging.exe`, or a product version with `-staging`).
- A build with uncommitted changes (the product version ends with `.dirty`), or a build without a Git commit.
- A version that is not newer than every installer on the page.
- A commit that is not on `main` of `D2RLoader/Installer` on GitHub. Push the commit first.
- A version whose tag `v<version>` already exists on GitHub.

The GitHub release is locked after the step "Published". Its tag `v<version>` points to the source commit and cannot move. A fix always needs a new version.

The same page has the Automatic Installer switch. It decides if the download page offers the installer. It can turn on only when the current installer is on GitHub. "Make current" in the installers list makes an older installer on GitHub current again.

## Signing

`build-installer.cmd` signs Setup and its uninstaller when the certificate `CN=D2RLoader` is in the Windows certificate store. See [development.md](development.md#build) and the "Code signing policy" in the [README](../README.md#code-signing-policy).

The scripts call the Python tools in `tools`. Their options are in the first lines of each file: `python -I tools/build.py --help`, `python -I tools/make-manifest.py --help`, and `python -I tools/publish.py --help`.
