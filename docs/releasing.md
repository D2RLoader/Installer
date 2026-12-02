# Releasing

This page is for the maintainer. It describes how a D2RLoader release and an installer release reach players.

## A D2RLoader release

The installer does not change for a D2RLoader release. It reads the manifest at `https://d2rloader.net/download/manifest.json`. The website makes the manifest from its release record, and the file addresses in it point to the files of the GitHub release in `D2RLoader/D2RLoader`.

The release page of the website (`https://admin.d2rloader.net/releases`) publishes a D2RLoader release from the signed release ZIP. It makes the GitHub release, checks the public files, and then switches the website and the manifest to the new release. The steps are in the release guide of the website project.

## Test a change of the installer

1. Run `run-tests.cmd`. It must end with `ALL TESTS PASSED`. See [development.md](development.md#tests).
2. To click through the pages yourself, run `python -I tests/try-wizard.py`. It uses fake game folders and a fake website on your PC (see [development.md](development.md#try-the-wizard)).

`build-installer.cmd <https address of a manifest>` makes a staging build, `out\D2RLoader-Installer-staging.exe`, that reads the manifest at that address. It never replaces the real installer, and the release page refuses it.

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

The scripts call the Python tools in `tools`. Their options are in the first lines of each file: `python -I tools/build.py --help` and `python -I tools/make-manifest.py --help`.
