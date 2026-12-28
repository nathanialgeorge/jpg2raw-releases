# jpg2raw-releases

This public repository holds the published JPG2RAW installers and their checksums, as GitHub release files.
There is no app source code here.

## Rules

- Never rename, replace or delete a published file. Download links and checksums point at the exact files.
  A fix is a new version.
- Releases, release notes, tags and files change only with the owner's explicit approval for that change.
- State signing only as the release page or a check of the files shows it. The v0.1.0 release notes say it is
  not signed with Apple or Microsoft certificates.
- Never tell people to bypass Gatekeeper, SmartScreen or any other system protection.
- Never commit secrets, license keys, customer data, photos, installers or build output.

## Check a release

1. Download every file on the [release page](https://github.com/nathanialgeorge/jpg2raw-releases/releases)
   into an empty folder, except GitHub's automatic source code archives.
2. In that folder run `sha256sum -c SHA256SUMS.txt`, or `shasum -a 256 -c SHA256SUMS.txt` on a Mac.
   Every line must end in `OK`.
3. Compare the file names with the release page. Every installer must be listed in `SHA256SUMS.txt`.

Report only what you ran and saw. Matching checksums do not show that a file is signed or that the app works.
