# Releasing

The steps to cut a release, in order. Everything here is a command you can paste; nothing
relies on remembering what was done last time.

## 1. Bump the version and write the notes

- `manifest.json`: set `"version"` to the new number.
- `CHANGELOG.md`: add a section at the top, linked to the release page it will get:

  ```markdown
  ## [1.3.0](https://github.com/jbodkin1/xload_chrome_ext/releases/tag/v1.3.0) — <date>

  ### What changed
  ```

## 2. Rebuild the store zip

Only the nine extension files go in, with `manifest.json` at the zip root — no docs, no
`store/`, no tooling. That list lives in `scripts/package-files.mjs`, which this script, CI,
the smoke test and the screenshot capture all read, so it is edited in one place:

```bash
node scripts/build-package.mjs                     # writes xload-retro-system-monitor-<version>.zip
unzip -Z1 xload-retro-system-monitor-*.zip         # exactly 9 entries, no directories
unzip -p xload-retro-system-monitor-*.zip manifest.json | node -p "JSON.parse(require('fs').readFileSync(0,'utf8')).version"
unzip -t xload-retro-system-monitor-*.zip | tail -1   # No errors detected
```

The script clears older `*.zip` files from the repo root and fails if the package does not
hold exactly the files in the list, so a half-built upload cannot reach the dashboard.

## 3. Check the listing copy against the files

`STORE-LISTING.md` repeats concrete numbers — manifest name and version, icon sizes,
character counts, image dimensions and the zip inventory — and every one of them drifts
quietly after a bump or a re-capture. `scripts/check-listing.mjs` re-derives them from the
repository and exits non-zero on any mismatch:

```bash
node scripts/check-listing.mjs             # also checks that every URL in the doc returns 200
node scripts/check-listing.mjs --offline   # files only, no network
```

Fix whatever it reports before committing; the doc is then checked, not remembered. The same
check runs offline in GitHub Actions on every push to `main` and on every pull request, so
drift fails the build long before release day.

After editing `STORE-LISTING.md`, regenerate the paste file with
`node scripts/build-submission-copy.mjs`. The check fails until it is regenerated, because
`store/SUBMISSION-COPY.txt` has to match the doc verbatim.

**A red `docs match the code` run blocks the merge.** Branch protection on `main` lists that
job — the name GitHub shows, not the workflow's `checks` name — as a required status check
(Settings → Branches). If a failing run ever leaves the merge button enabled, the rule has
been removed or loosened: restore it rather than merging on trust.

**Before tagging, run the package itself.** `node scripts/smoke.mjs` loads the zip from step 2
in a throwaway Chrome profile, opens the popup through the toolbar action, and fails if the
graph stops drawing its trace, the load readout stops matching the newest sample, a setting
does not survive a reload, or Chrome records a manifest, install or runtime error. It needs
Chrome installed and the zip on disk, and it refuses to run against a package whose files
have drifted from this repository.

Run it twice — once in the browser's default language and once with `--catalog=fr`, which is what
CI does. The French run renders the French messages in place of the browser's and checks every
readout against that catalog, so a translation regression fails before it reaches the listing:

```bash
node scripts/smoke.mjs
node scripts/smoke.mjs --catalog=fr
```

## 4. Land the release commit through a pull request, then tag

`main` is protected: a direct `git push origin main` is rejected with `GH006` until the
`docs match the code` check has passed on that commit. The release commit therefore travels
on a branch like any other change, and the tag goes on the merge commit afterwards.

```bash
VERSION=$(node -p "require('./manifest.json').version")
ZIP="xload-retro-system-monitor-$VERSION.zip"
RELEASE_BRANCH="release/$VERSION"

git checkout -b "$RELEASE_BRANCH"
git add manifest.json CHANGELOG.md "$ZIP"
git commit -m "Release $VERSION"
git push -u origin "$RELEASE_BRANCH"

gh pr create --base main --head "$RELEASE_BRANCH" \
  --title "Release $VERSION" \
  --body "Version bump, changelog entry and store zip for $VERSION."
gh pr checks --watch                 # the required check; exits non-zero if it fails
gh pr merge --rebase --delete-branch

git checkout main
git pull --ff-only
git tag -a "v$VERSION" -m "xload $VERSION"
git push origin "v$VERSION"
```

If the check fails, `--watch` exits non-zero and `gh pr merge` refuses; fix the cause, push
to the branch again and the check re-runs. Tags are not covered by branch protection, so the
tag push behaves as before and points at the commit the check passed on.

## 5. Publish the release with notes from the changelog

`scripts/release-notes.mjs` prints one section and handles both heading styles (plain
`## 1.0.0` and linked `## [1.1.0](…)`), so the notes can never drift from the file.

Re-derived here so this step works in a fresh shell:

```bash
VERSION=$(node -p "require('./manifest.json').version")
ZIP="xload-retro-system-monitor-$VERSION.zip"

gh release create "v$VERSION" --title "xload $VERSION" \
  --notes-file <(node scripts/release-notes.mjs "$VERSION")
```

## 6. Attach the package

Re-derived here so this step works in a fresh shell:

```bash
VERSION=$(node -p "require('./manifest.json').version")
ZIP="xload-retro-system-monitor-$VERSION.zip"

gh release upload "v$VERSION" "$ZIP"
gh release view "v$VERSION" --json assets -q '.assets[] | "\(.name) \(.size)"'
```

## 7. Make it the latest release

GitHub marks whichever release is newest by tag creation date, so creating an old tag
afterwards steals the label. Re-derived here so this step works in a fresh shell:

```bash
VERSION=$(node -p "require('./manifest.json').version")
ZIP="xload-retro-system-monitor-$VERSION.zip"

gh release list --limit 5          # check the "Latest" column
gh release edit "v$VERSION" --latest
gh api repos/jbodkin1/xload_chrome_ext/releases/latest -q .tag_name
```

## 8. Verify the release end to end

Steps 6 and 7 do the attaching and the Latest flag; this step proves the result. One command checks
the tag and that it is on `main`, the package committed at that tag, the asset GitHub serves — name,
byte count and the sha256 of the download — the Latest flag, the release body against the changelog
section it came from, and the pinned privacy URL:

```bash
node scripts/verify-release.mjs
```

It reads the version from `manifest.json` and the repository from `origin`, needs network access to
`api.github.com`, and exits non-zero with each failing line named. `--version=1.3.0` checks an older
release: its tag, its asset and its notes, without the Latest flag or the listing URL, which only
belong to the version being released.

## 9. Check what the store serves, once the update is live

The store is the one place nothing else looks at. Everything above checks the repository; this
reads the public listing in both languages and compares it with the repository — version, name,
summary, the first line of each detailed description and the number of screenshots:

```bash
node scripts/check-published.mjs
```

Run it after the store has approved the update, not before: the public listing lags the dashboard,
so until then it fails on the version, the English description and both French fields. It is a
release step rather than a pull-request check for exactly that reason — the `published` workflow in
Actions runs the same command by hand, from **Run workflow**, for a release done on GitHub.

## After the release

- The Chrome Web Store upload uses the same zip attached to the release.
- The store's privacy policy URL is pinned to the release tag, and `scripts/check-listing.mjs`
  derives it from `manifest.version`: a version bump fails the docs check until `STORE-LISTING.md`
  names the new tag, so move the field in the dashboard at that point too.
- Store listing copy, assets and privacy-tab answers live in `STORE-LISTING.md`; the
  screenshots, promo tile and marquee are in `store/`. After editing either, re-run
  `node scripts/check-listing.mjs`.
