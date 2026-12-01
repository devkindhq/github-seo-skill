# OSS readiness lessons from follow-up fixes

Lessons taken from real follow-up commits that fixed a first open-source-readiness pass.
Source: gitleaks-guard commit `43da95c` on `feat/open-source-ready`, 2026-12-01, written by
the repo owner after reviewing an agent-produced readiness PR. The commit message said:
"fix: pass CI on Python 3.9 and correct public docs". Every lesson below is [observed]
from that commit unless noted.

## Philosophy

A first readiness pass makes the repo look ready. Follow-up fixes make it actually ready.
The difference shows under three conditions: a clean machine, a hostile reader, and time.
The first pass optimises structure; the follow-up optimises truth and supply chain.
Check for these classes of defect after any readiness PR, not only the one named here.

## 1. CI must run on the versions the docs claim

`actions/setup-python` has no Python 3.9 build for new runner images. The README claimed
"Python 3.9 or later". CI on 3.9 failed or could not start [observed]. The fix runs the
matrix in `container: python:${{ matrix.python-version }}-slim`, not `setup-python`.

- The oldest supported version matters most: 3.9 is the `python3` that macOS Command Line
  Tools ship [observed]. Users on that version are real.
- Pin the version you claim. If the docs say 3.9+, CI must execute 3.9.
- Use containers when `setup-python` lacks the build. Note the image is frozen after
  upstream EOL but still pullable.
- Set `fail-fast: false` so one matrix leg does not hide the other.
- Set `timeout-minutes` so a hung scan cannot burn a whole runner hour.

## 2. Pin and checksum every CI download

The first pass downloaded gitleaks with `curl | tar` and no checksum [observed]. The fix
downloads in Python, verifies SHA-256 against a pinned digest, then extracts [observed].

- An unpinned download in CI is a supply-chain hole in a security plugin. That is worse
  than in an average repo.
- Pin the release version AND the SHA-256 digest. Fail the job on mismatch.
- Pin action versions too: the fix moved `actions/checkout` from a mutable tag to a
  full commit SHA [observed].

## 3. Do not overstate eval claims

The first pass stated "detected 57 of 60" next to a competitor [observed]. The follow-up:

- Added the false-positive row (1 vs 0 on 22 negatives). Publish both sides of the score.
- Restated what the numbers measure: pattern coverage on fakes, not real-world accuracy.
- Kept the caveat visible at the claim, not only in a linked file.
- Marked unverified assumptions as unverified, in the README itself.
- Named the exact commands each tool ran (`ggshield secret scan path`, not the AI hook).

The template rule "one number per sentence with its unit and method" is necessary but not
sufficient. A comparison table needs: both tools' scores, both false-positive counts, the
exact command per tool, and the reading instruction next to the table.

## 4. One maintainer identity, stated consistently

The first pass wrote "Maintained by Uzair Ahmed" (a person). The fix changed it to
"Maintained by [Devkind](https://devkind.com.au)" (the org) [observed]. The template says
"Built by Org. Maintained by Name", but the owner chose org-only. Reason inferred: a
person-named maintainer invites direct email and personal exposure; the org line routes
contact and survives maintainer changes. Follow the owner's choice on identity wording;
offer both, apply one.

## 5. Real contact channel over GitHub-only forms

The first pass routed conduct and security reports through the GitHub private
vulnerability advisory form [observed]. The fix routed them to security@devkind.com.au and
made the GitHub form secondary [observed].

- A GitHub form works only if private vulnerability reporting is enabled. It was OFF in
  this repo at audit time. Docs that point at a disabled feature are broken docs.
- Email works regardless of repo settings. Prefer an email the org controls.
- SECURITY.md: state supported versions as "the latest release and the tip of main", not a
  version table that goes stale [observed].

## 6. Move depth out, then update every pointer

The first pass moved the Limitations section from README to `docs/SETTINGS.md` but left
CONTRIBUTING.md, the PR template and SECURITY.md pointing at the README section [observed].
The fix repointed all of them.

- After any content move, grep the repo for references to the old location.
- Check CONTRIBUTING, PR templates, SECURITY.md scope sections and issue templates first.

## 7. Delete decorative sources

The first pass kept `assets/icon.svg` as an icon "source" [observed]. The fix deleted it
and shipped a house-style PNG icon plus a social preview image [observed].

- The plugin directory scan flags files it cannot classify. An unreferenced SVG in the
  plugin folder is risk without value. Keep only what is referenced.
- Add `assets/social-preview.png` (1280x640) to the repo, and reference it in the README
  top so link unfurls carry the image. The repo owner still sets it in Settings.

## 8. Honest scope lines

The follow-up added one line to the PostToolUse table: other tools' output "reaches the
model with a warning only" [observed]. The first pass omitted this. State what the plugin
does NOT prevent, in the README, next to the claim. A security tool that hides its gaps
invites the exact leak it promises to stop.

## 9. Changelog as a record of the fix

The follow-up rewrote the 0.2.0 CHANGELOG entry to include the CI matrix, the checksum
pin, the moved settings reference and the fixed test [observed]. The changelog records what
shipped, not what each agent intended. Update it after verification, not before.

## Checklist to run on any readiness PR

1. Does CI actually run the oldest Python the README claims? (container, not setup-python)
2. Is every CI download pinned to version and SHA-256? Are actions pinned to commit SHAs?
3. Is there a `timeout-minutes` on the job?
4. Do comparison tables show false positives and exact commands, with caveats inline?
5. Does every doc point to a feature that is actually enabled (advisory form, Pages)?
6. After content moves, did you grep for stale pointers?
7. Are unreferenced decorative files removed from the plugin folder?
8. Does the README state the tool's gaps next to its claims?
9. Is the maintainer identity one consistent line, org or person, per the owner's choice?
10. Was the changelog updated after verification?
