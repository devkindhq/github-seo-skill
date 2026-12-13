# Claude plugin directory

Generalised from one real submission at `claude.ai/directory/manage` on 2026-11-02
[observed, 2026-11-02]. The portal and its checks change, so re-check each step before
repeating this. Anything not seen during the run is marked [unverified].

## Decide first

Answer three questions before any plugin work. Questions 1 and 2 are from the Anthropic Software
Directory Policy 1D and 3A [verified, 2026-11-05]. Question 3 is from the portal [observed, 2026-11-11]:

1. Does the plugin collect user data or connect to a remote service? Then it needs "a clear,
   accessible privacy policy link". Without one, do not submit yet.
2. Does it collect or return personal data about people other than the user, such as emails or
   profiles? Then tell the owner it may be refused even with a privacy policy, because software
   must protect "the privacy interests of third parties".
3. Is the submitting organisation Verified? If not, the directory refuses each file in the plugin
   folder that is not Markdown, text, JSON, YAML or an image, and each file that starts with `#!`.
   Read "Organisations that are not Verified" before you prepare the plugin.

Submit or skip is the owner's call.

If the answer is skip, change no files: the directory reads only what you submit. The plugin files
(`.claude-plugin/`, `.mcp.json`, plugin skills) still serve everyone who installs from the repo,
through its own `marketplace.json` or `/plugin marketplace add owner/repo`. Keep them unless the
owner wants the plugin gone everywhere. To find other marketplaces that list the repo:

```bash
gh search code "owner/repo" --filename marketplace.json
```

The search finds only marketplaces in repos you can read, so zero results do not prove that
nothing depends on the files.

## Organisations that are not Verified

The portal shows these rules. The public docs do not state all of them, so re-check them before each submission.
Unless a line has its own label, the source is one refused version and one draft validation
[observed, 2026-11-11].

- **Refused now:** a plugin folder with a file that, "whatever its name", is not Markdown, text,
  JSON, YAML, or a PNG, JPEG, GIF, WebP or ICO image. Also refused: a file that starts with `#!`,
  a package manager configuration file, and a text file that is not UTF-8 or has NUL bytes. A
  license, a readme, `.gitignore` and the icon can stay if they are UTF-8 text or an allowed
  image and do not start with `#!`.
- The portal's list and the public checklist disagree on two formats. The portal's list accepts
  ICO and omits SVG. The public checklist permits SVG and font files, and holds `.ico`
  [verified, 2026-11-13, claude.com/docs/plugins/pre-submission-checklist.md]. Use PNG, and keep
  SVG, ICO and font files out of the plugin folder [inference].
- **Marked "not refused yet":** a local MCP server, and `package.json` fields outside the
  portal's list, such as `mcpName`. For a mod, the portal says that later only Verified
  organisations can submit one.
- Other teams report that the directory already refuses local MCP servers, mods and command hooks
  [observed, 2026-11-11, third-party reports in
  [anthropics/claude-plugins-official#7024](https://github.com/anthropics/claude-plugins-official/issues/7024)].
- The portal says "Verified means Anthropic knows your organization is a real company". No way to
  apply was found, and the teams in that issue report none [observed, 2026-11-11].
- Validate on a draft can report a rule as "not refused yet" while the scan after submission
  refuses another plugin for that rule. Do not treat a clean Validate as proof [inference].

List the files the directory is likely to refuse. Run this in the plugin folder:

```bash
git ls-files | grep -v -i -E '\.(md|txt|json|ya?ml|png|jpe?g|gif|webp)$' | grep -v -E '(^|/)(LICENSE|\.gitignore)$'
git ls-files -z | xargs -0 awk 'FNR==1 && /^#!/ {print FILENAME}'
```

The first command also lists `.ico` files, because the public checklist holds them. The commands
go by file name and first line. They do not check package manager configuration
files, text encoding or NUL bytes.

If a script is only for CI, move its checks into the workflow file. If a skill runs a script,
write the checks as commands in a reference file. For a plugin in a subfolder, the directory
"reads and scans only that folder" [verified, 2026-11-11, claude.com/docs/plugins/submit.md]. A
few validation checks still read the whole repo, such as the size limits and `.gitattributes`
[verified, 2026-11-11, claude.com/docs/plugins/pre-submission-checklist.md].

## Prerequisites

- A paid claude.ai plan [observed, 2026-11-02]. On Team and Enterprise, the submitter needs the
  Owner role or, on Enterprise, a custom role with the Directory permission [verified, 2026-11-02,
  claude.com/docs/directory/publish.md].
- A GitHub repo with `.claude-plugin/plugin.json` [observed, 2026-11-02]. The repo can stay
  private while you validate and submit, but must be public before the listing goes live
  [verified, 2026-11-02, claude.com/docs/plugins/submit.md]. For a private repo, the Claude
  GitHub App must be installed on the repo and connected to your Claude organisation, and you
  must agree to the source upload [verified, 2026-11-13, same page].
- A GitHub account with push access to the repo, used by the submitter [observed, 2026-11-02],
  and connected on claude.ai in the submitting organisation [verified, 2026-11-02, same page].
- The listing belongs to the organisation you submit from. Submit from the organisation that
  should own it long term [verified, 2026-11-02, claude.com/docs/directory/publish.md].
- Limits: at most 10 submissions per organisation per 24 hours (drafts and withdrawn
  submissions count), and one submission per repo and folder [observed, 2026-11-02].

## Set these before the first submission

The submission dashboard's Listing tab reads details from `plugin.json` when the submission is
created. Newer versions do not update them. Only the display name and short description shown in
the directory follow the live version [observed, 2026-12-13, directory dashboard Listing tab].
Fixed fields seen: homepage, documentation, support, privacy and terms links, icon, keywords,
license, author.

Checklist before the first submit:

- `homepage` on your own domain, never the GitHub repo. For a plugin about another brand, use a
  path such as `<your-domain>/<brand>`.
- `displayName` in the form "<Brand> X by <Maker>" when it names a brand you do not own.
- `icon` set in `plugin.json` and pointing at final art.
- Documentation and support links on your own domain.

Already submitted: pushing a new version does not change those fields. The Edit button opens
Settings (auto-publish, contact email, tracked branch, delist), not the listing [observed,
2026-12-13]. Help and appeals has no general request form: it shows Verified status, domain
ownership proof and existing cases [observed, 2026-12-14]. To reach Anthropic about a plugin,
open the plugin in the portal, open its menu and select Get help or Contact Anthropic, or email
the directory team address the docs give, where replies can be delayed. Include the listing name,
the organisation and the status shown [verified, 2026-12-14,
claude.com/docs/directory/submission-status.md]. Whether they will change stored listing fields
is not documented [unverified]. A new submission is the only self-serve route and likely loses
the published listing [inference].

Appeals: each decision can be appealed once. If Anthropic agrees on a refused version, that
version is published, but a new commit replaces the version and the appeal no longer applies.
Appeal a rejected submission before you edit or resubmit it [verified, 2026-12-14,
claude.com/docs/plugins/submit.md].

## The five steps

1. **Source.** In the portal, select Submit new, then Plugin bundle [verified, 2026-11-02,
   claude.com/docs/plugins/submit.md]. Point the portal at the repo and folder.
2. **Listing details.** Name, description, icon and related listing fields.
3. **Data handling.** Questions on personal data, whether the plugin sends data to other
   services (declare this in the README), retention, and users under 18 [observed, 2026-11-02].
4. **Compliance.** Four acknowledgements: the Directory Terms and Policy, accuracy of the privacy
   policy, no credential exfiltration, and consent to be contacted. The submitter ticks these
   personally. An agent must not tick them on the owner's behalf.
5. **Review and submit.** An automated scan runs first. Held items go to a human reviewer.
   Approval is not guaranteed, and no review-time estimate was shown [observed, 2026-11-02].

## Prepare the plugin

- The plugin folder is the folder that holds `.claude-plugin/plugin.json`, and installers get that
  whole folder [verified, 2026-11-03, claude.com/docs/plugins/pre-submission-checklist.md]. If it
  is the root of a repo that also holds the server's `package.json` and `yarn.lock`, every install
  shows a note that the listed packages were not installed, because plugin installs do not support
  yarn or pnpm lockfiles [observed, 2026-11-03, `claude plugin list`]. A server that runs from
  npm through `npx` never uses those packages, so the note does not affect it [general].
- Set `displayName`, and set `icon` to a path inside the plugin, such as ./assets/icon.png. The
  directory reads `icon`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and
  `termsOfServiceUrl` from `plugin.json` only [verified, 2026-11-03,
  code.claude.com/docs/en/plugins-reference].
- Add a README "Network access and data" section: what the plugin downloads, which hosts it calls,
  what each request carries and what it stores. The checklist asks the README to describe
  everything the plugin runs, sends or fetches [verified, 2026-11-03, pre-submission checklist].
- Run `claude plugin validate .` in the plugin folder before you push. It checks syntax and schema
  only, so the portal's Validate still runs [verified, 2026-11-03, pre-submission checklist].

## Validate

Validate runs 7 checks and reports three kinds of result: Blocking findings, policy holds and
warnings [observed, 2026-11-02]. After submission, the scan can also refuse a version by directory
policy (see "Organisations that are not Verified"). Validate is commit-specific, so re-run it after every push that
touches a fix [observed, 2026-11-02].

| Trigger seen | Result | Fix that cleared it |
|---|---|---|
| A doc that told users to reuse the token of their GitHub CLI login in a command | Policy hold, "Uses a credential from the user's machine" | Tell users to supply their own token |
| An `npx ... add` install line in the README | Non-blocking "download-and-execute" warning (cause inferred, [unverified]) | Add a README "Network access and data" section |
| No PNG icon in `.claude-plugin/` | Warning | Add the icon |
| No display name or marketplace description | Listing fields incomplete | Add `displayName` in `plugin.json` and `description` in `marketplace.json` |

All rows [observed, 2026-11-02].

### Documented rules for packages and files

From claude.com/docs/plugins/pre-submission-checklist.md [verified, 2026-11-02; the brand row
2026-11-05; the MCP server command row 2026-11-09]. The launcher rule lists `npx`, `bunx`, `pnpm dlx`, `yarn dlx`,
`uvx`, `pipx run` and `uv run` only.

| Rule | Result if broken |
|---|---|
| Pin every package a launcher runs to an exact version, such as `npx <pkg>@1.2.3` | Blocks, "Unpinned npx launcher" |
| A launcher with an exact pin | Still held for a reviewer, "Runs a pinned npx or uvx package" |
| `.npmrc` or another file that sets a registry or package source, in a plugin with a launcher | Blocks |
| `package.json` beside `package-lock.json`, `npm-shrinkwrap.json`, `bun.lock` or `bun.lockb` in the plugin folder root | Held for a reviewer, "Dependencies install from a lockfile". `yarn.lock` is not on the list |
| `name`, `displayName` or `author.name` could be mistaken for a well-known brand that is not yours | Held for a reviewer, "Name matches a known brand" |
| Start each local MCP server by running a file in the plugin with plain arguments, not through a shell or a package-manager script such as `npm run` | Held for a reviewer, "MCP server command wasn't read" |
| Keep every file that is not an image or font under 256 KiB | Held for a reviewer |
| Keep the plugin to 512 files or fewer | Held for a reviewer |
| Do not write the path of a bundled image or font in backticks or a code block, and do not refer to it from a command, hook or script | Held for a reviewer, "Image or font file that the plugin's code could run" [verified, 2026-11-11, same page] |
| Links, e-mail addresses or repository owner pass as a brand's, such as a homepage that is a repo under the brand name [observed, 2026-12-13, directory policy finding] | Refused, "Address or repository owner passes as a brand's, not proved". Fix: links that carry your own name, such as `<your-domain>/<brand>`. The check reads the homepage stored at the first submission [inference] |
| The main thing the plugin does is generate images, video, audio, voice, music, avatars or 3D with AI models [observed, 2026-12-13, directory policy finding] | Refused. Only fix: remove generation so the main job is something else, or limit output to fixed renders (charts, slides, exports) and arranging media the user supplies |
| Commands, scripts or settings that name a file to run, or files in `bin/` [observed, 2026-12-13, directory policy finding] | Finding. Fix: take the file name out of commands, or a Verified organisation ships the code as a readable script |
| Text that tells the user to install or download code (a server set-up command, a clone, a package runner) in an organisation that is not Verified [observed, 2026-12-13, directory policy finding] | Finding that can refuse the version. In docs it clears by rewording. For an install command, point to the tool's own install instructions instead |

AI media generation, from the directory policy, section 4B: software that uses AI models to
generate images, video or audio is not allowed, except "design-focused image software" that only
creates visual aids such as slides, diagrams, charts, UI mockups, logos or other design assets,
and does not offer standalone image generation as a service. Text-to-image, image editing and
people generation that are not purely design focused, plus all video and audio generation, are
excluded [verified, 2026-12-14, support.claude.com/en/articles/13145358]. A plugin whose skills
stay inside design assets has a documented case; general image generation does not [inference].

The checklist does not name `docker run`. A `docker run` command does not run a file in the plugin,
so expect the same "MCP server command wasn't read" hold [inference, 2026-11-09].

### Scanner false positives (second submission, 2026-11-02)

Two more plugins went through Validate on 2026-11-02. The scanner reads text in skills and
READMEs, not only code, so documentation can trigger holds [observed, 2026-11-02].

| Trigger seen | Result | What happened |
|---|---|---|
| One skill doc example that read an API key from an environment variable, next to a network call | Two policy holds, "Uses a credential from the user's machine" | Cleared after the example read was rewritten as pseudocode and the variable renamed [observed, 2026-11-02] |
| The English word "pass" in skill prose, such as "a later pass can reference" | Same credential hold, worded as reading the installer's "pass" (the `pass` password manager), paired with a documented `curl` upload | Rewording one instance surfaced the next. The scanner reports one hit per run, and the word appears in dozens of skill bodies. Left for reviewer confirmation [observed, 2026-11-02] |
| Many example images (66 files) in the repo | Policy hold, "Image or font file that the plugin's code could run" | Not fixable without removing or relocating the images, so the plugin goes to a reviewer [observed, 2026-11-02] |
| Docs saying to run a `curl` command that a tool returns, and some PNG files | Non-blocking "download-and-run" warning | Doc-only mentions need no change per the portal. Only PNGs were flagged, not the WebP files. Converting five flagged PNGs to WebP was tried; whether that clears the warning is [unverified] |

Each hold on a skill-text false positive can be left for reviewer confirmation instead of
being chased, when the plugin is going to a reviewer anyway [general].

Icon: the docs allow complete PNG, JPEG, GIF and WebP images, every file under 5 MiB, with no
stated pixel size or shape [verified, 2026-12-13, claude.com/docs/plugins/pre-submission-checklist
and code.claude.com/docs/en/plugins-reference]. Community reports say square PNG or JPEG, 512 to
2048 px, under 2 MB, and that the icon locks on first submission [unverified]. A square PNG at
1024 px meets both. The dashboard shows icon state separately, such as "Waiting for review" or
"Expired" [observed, 2026-12-13].

## Publishing and updates

The review step offers an auto-publish toggle. The dashboard Settings now show the Claude GitHub
App picking up pushes in minutes, and a scheduled check about every 6 hours. The push webhook is
replaced by the app: it cannot be rotated or set up again. Remove it in the dashboard, then in
GitHub Settings, Webhooks [observed, 2026-12-13]. Earlier (2026-11-02) the portal offered a push
webhook with a URL and secret as the recommended mode [observed, 2026-11-02].

Version states [observed, 2026-12-13]:

- A newer push marks earlier versions "Superseded".
- "Serving" is the live version.
- The dashboard says "New listings and updates can take up to an hour to show".

## Other routes

- `anthropics/claude-plugins-official` is by partner contact only [observed, 2026-11-02].
- Your own `marketplace.json` lets users run `/plugin marketplace add <owner>/<repo>` [general].
- A skills.sh listing is automatic, built from `npx skills add` telemetry [observed, 2026-11-02].
- `/plugin install <name> --marketplace <owner>/<repo>` adds the marketplace and installs in one
  step. It needs Claude Code v2.1.275 or later [verified, 2026-11-02,
  code.claude.com/docs/en/plugins/publish.md].
- The directory no longer accepts desktop extension (MCPB) listings. Ship a local MCP server
  inside a plugin bundle instead [verified, 2026-11-02, claude.com/docs/directory/publish.md]. For an
  organisation that is not Verified, read "Organisations that are not Verified" first.
