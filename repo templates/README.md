# .NET nanoFramework v2 README templates: guide for AI agents

This folder holds the v2 README pattern for .NET nanoFramework library repos. Use it when you create a README for a new repo or update the README of an existing one. Each library repo has two text files that ship inside its NuGet package(s):

| Repo file | Packed into the NuGet package as | Where people see it |
|:--|:--|:--|
| `README.md` | `docs\README.md` (nuspec `<readme>`) | GitHub repo page and the NuGet.org package page |
| `assets/readme.txt` | `assets\readme.txt` | Visual Studio, when the package is installed |

## Files in this folder

| File | What it is |
|:--|:--|
| `README.template.md` | The README template. Placeholders look like `{{Name}}`. |
| `README.example-System.Net.Http.md` | A filled-in example for a multi-package repo. Copy its style, not its content. |
| `readme.template.txt` | The `assets/readme.txt` template. |
| `readme.example-System.Net.Http.txt` | A filled-in example of `readme.txt`. |
| `nf-readme-header.png` | The shared header banner. It lives in `nanoframework/Home/resources/readme/`; never copy it into a repo. |
| `README.md` | This guide. |

The reasoning behind the pattern is in the proposal doc "nanoFramework v2 README pattern proposal". Do not redesign the pattern in a repo PR. If something doesn't fit, say so in the PR description.

## Golden rules

1. **One file, two places.** The same README renders on GitHub and on NuGet.org. NuGet.org renders plain CommonMark only.
   - No HTML tags (`<img>`, `<div>`, `<picture>`, `<p align>`, HTML comments).
   - No GitHub alerts such as `> [!NOTE]`. Use `> **Note:** ...`.
   - No relative links or relative image paths. Every link and image is an absolute URL. For repo files use `https://github.com/nanoframework/<RepoName>/blob/main/<path>`.
   - Images only from `raw.githubusercontent.com`, `img.shields.io`, `dev.azure.com` or `sonarcloud.io`.
   - No in-page anchor links. Refer to sections by name.
   - Invisible markers use link-reference comments: `[//]: # (text)`.
2. **The footer is not yours to edit.** Copy the block between `[//]: # (BEGIN nf-footer ...)` and `[//]: # (END nf-footer)` exactly as the template has it. Only `{{RepoName}}` is replaced. A bot will update it centrally later.
3. **Never guess values.** Package IDs, pipeline names, pipeline definition IDs and SonarCloud keys have to come from the repo or from the existing README. If you can't find a value, leave the `{{placeholder}}` in place and list it in your PR description. A wrong badge or link is worse than a visible placeholder.
4. **Keep the library's own content.** The header, the Packages table and the footer come from the template. Everything in the middle (quick start, usage, compatibility, differences from .NET) is the library's material and is kept, tidied and moved under the template's headings.
5. **ASCII for `readme.txt`.** See the readme.txt section below.

## Placeholders

| Placeholder | Meaning | Where to find it |
|:--|:--|:--|
| `{{PackageId}}` | NuGet package ID of the main package, used as the H1 | `.nuspec` `<id>` |
| `{{PackageId2}}` | Further packages (one table row each) | Each `.nuspec` in the repo |
| `{{RepoName}}` | GitHub repo name, as in `github.com/nanoframework/<RepoName>` | The repo URL |
| `{{SonarProject}}` | SonarCloud project key | The Quality Gate badge URL in the current README (`project=...`) |
| `{{AzDoProject}}` | Azure DevOps project name | The Azure Pipelines badge URL in the current README |
| `{{MainPipeline}}`, `{{MainDefId}}` | Pipeline name and definition ID for the **main** branch | The current README's build badge (`_apis/build/status/<name>`, `definitionId=<id>`) |
| `{{DevPipeline}}`, `{{DevDefId}}` | Pipeline name and definition ID for the **develop** branch | Not in the current README. Main and develop use different pipelines. Look in Azure DevOps if you have access; otherwise leave the placeholders and report them. |
| `{{Language}}`, `{{lang-code}}` | Translation language name and file suffix, for example `简体中文` and `zh-cn` | The repo's `README.<code>.md` files |
| `{{ApiDocsUrl}}` | API reference page for `readme.txt` | See the readme.txt section |
| `{{Short description}}` | One line per package in the Packages table | The nuspec `<description>` or the current README |

## Creating a README for a new repo

1. Read the repo's `.nuspec` files. Note every package ID and check that `<readme>` points to `docs\README.md` and that `README.md` and `assets\readme.txt` are in `<files>`. If not, fix the nuspec in the same PR.
2. Copy `README.template.md` to `README.md` in the repo root and fill the placeholders using the table above.
3. Write the one-sentence pitch: what a developer can do with the library on a device, in plain words. No marketing language.
4. Write the Quick start: the smallest program that shows the library working, under 25 lines of C#. It must be code that compiles against the library's real public API. Check names against the source; do not invent members.
5. Add Usage sections (`###` per feature). Link to docs.nanoframework.net for long walkthroughs instead of growing the README past about 300 lines.
6. Packages table:
   - One row per NuGet package the repo publishes. Single-package repos have one row: delete the `{{PackageId2}}` row.
   - Stable (main) cell: NuGet stable badge plus the main-branch build badge. Preview (develop) cell: NuGet preview badge plus the develop-branch build badge.
7. Keep or delete the OPTIONAL blocks (language bar, firmware note, Compatibility, Differences from .NET). Delete the `[//]: # (OPTIONAL ...)` comment lines along with the blocks that don't apply, and also from the blocks you keep.
8. Create `assets/readme.txt` from `readme.template.txt` (see below).
9. Run the checks at the end of this guide.

## Updating an existing README

1. Read the current `README.md` and the nuspec(s). Collect the values for the placeholders from the badges and links already there.
2. Sort the existing content:
   - **Keep, under the template's headings:** description of the library, usage examples, compatibility tables, notes about differences from .NET.
   - **Replace:** the "Welcome to the ... repository" title (the H1 is the package ID), the logo image and horizontal rule at the top, the Build status table (replaced by the Packages table), and the old footer (Feedback, Credits, License, Code of Conduct, .NET Foundation, replaced by the managed footer block).
   - **Take out:** repo-only material such as building from source, unit-test setup, vstest command lines and folder structure doesn't belong in a package README. Do not create a `CONTRIBUTING.md` or any other new file for it: contributing is covered by the guide on docs.nanoframework.net, which the footer links to. List what you removed in the PR description so the maintainers can decide where it goes.
   - **Convert:** relative links to absolute, `> [!NOTE]` alerts to `> **Note:**`, HTML to Markdown.
3. If the README is empty between the build table and the footer, add at least a pitch and a Quick start. Ask for help rather than inventing API details.
4. A **deprecated** package replaces its body with a single `> **Deprecated:** ...` line naming the replacement. Keep the header and footer.
5. If the repo has translated READMEs (such as `README.zh-cn.md`), keep the language bar and give every translation the same header and footer. Translate only the body text and headings, not the badges, links or the managed footer URLs.
6. Update `assets/readme.txt` to the new template. Keep the per-library API docs URL that is already there.

## The language bar (optional)

Only for repos with translated READMEs. It sits between the banner and the H1:

```markdown
**English** · [简体中文](https://github.com/nanoframework/<RepoName>/blob/main/README.zh-cn.md)
```

The current language is bold and unlinked; the other languages link to their file with an absolute URL. In a translated README, the translation is the bold one and English becomes the link.

## assets/readme.txt

The template is `readme.template.txt`. Rules:

- **Pure ASCII, LF line endings, no BOM, at most 78 columns per line.** Check this after every edit. Do not use Unicode box characters, braille or tabs.
- **Do not change the ASCII banner.** Copy it byte for byte from the template.
- Keep the group order: Learn, Get help, Get involved, Follow us, then the closing .NET Foundation line. Each link line is two spaces, the label padded to 24 columns, then the URL.
- The only per-library line is **API reference**. Set `{{ApiDocsUrl}}` to the docs-site page for the library's own namespace, for example `https://docs.nanoframework.net/api/System.Net.Http.html`. Use the value already in the repo's current `readme.txt` only if it points at the library's own page; if it points at a different namespace or the API index, fix it. Open the URL to confirm that the page exists. If you can't verify it, keep the existing value and mention it in the PR.
- URLs to nanoframework.net carry `?ref=vs-readme`; links to docs.nanoframework.net, GitHub and Discord stay untagged.

## Link tagging in README.md

Links to `nanoframework.net` (not docs.nanoframework.net) end in `?ref=readme`, so the website stats attribute the traffic. The template already has them; keep them and use the same tag on any new nanoframework.net link.

## Checks before opening the PR

Run these in the repo root. Each should print nothing unless it says otherwise.

```bash
# 1. Leftover placeholders (list any that you could not fill in the PR description)
grep -n '{{' README.md

# 2. Relative links or images (anything not starting with http, # or mailto)
grep -nE '\]\((\.|/|[A-Za-z0-9_-]+\.md)' README.md

# 3. HTML tags and GitHub alerts
grep -nE '<[A-Za-z/!]' README.md | grep -v '^\s*\[//\]'
grep -n '\[!\(NOTE\|TIP\|IMPORTANT\|WARNING\|CAUTION\)\]' README.md

# 4. Footer markers present exactly once each (expect 1 and 1)
grep -c 'BEGIN nf-footer' README.md; grep -c 'END nf-footer' README.md

# 5. readme.txt: non-ASCII bytes, long lines, CRLF (expect no output)
grep -nP '[^\x00-\x7F]' assets/readme.txt
awk 'length > 78 {print FILENAME": "FNR": "length}' assets/readme.txt
grep -c $'\r' assets/readme.txt
```

Then check by eye:

- The H1 is the main package ID. Every package ID in the nuspecs is in the Packages table.
- Every badge and link URL has its placeholders replaced and uses the right branch (`main` in the Stable cell, `develop` in the Preview cell).
- The Quick start code compiles against the library's real API.
- Everything removed from the old README (repo-only content included) is listed in the PR description.

## Pull request

- **Follow the repo's PR template strictly.** If the repo has none, use the organization-wide template (the `.github` repo of the nanoframework org). Fill in every section and checkbox it asks for; don't delete sections or replace the template with your own text.
- **Target `develop`**, unless you were told to use another branch.
- Add what the template doesn't cover, in the place it provides for notes:
  - New README or update.
  - Placeholders you couldn't fill, with where you looked.
  - Content you removed from the old README.
  - Anything in the template that didn't fit this library.
- Don't add files beyond `README.md`, `assets/readme.txt` and any nuspec fix this guide calls for.

A README fix only reaches NuGet.org with the next package version, so don't expect the NuGet page to change at merge time.
