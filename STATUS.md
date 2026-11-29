Updated 2026-11-29, version 0.9.1, build 8135f80

## What it is

Secuens is an open plain-text notation that lets anyone writing a production script put lighting, sound, video, camera and other technical cues right where they happen in the script. A Secuens file stays readable in any text editor and opens as a normal script in any Fountain app.

## What works now

- The public draft specification (v0.9.1), with the core cue form, triggers (`on`, `after`, `with`), metadata, warnings (`warn`) and numbering rules.
- A placeholder form `LX (): Dark` for cues that don't have a number yet ("Phase 0"), so you can capture an idea before you give it a number.
- Reference parsers in Python and JavaScript that read a script and list every cue with any warnings.
- Validators in Python and JavaScript: 48 test cases, and all of them pass in both languages.
- Five example scripts (basic theatre, musical, film shoot, conference, newscast). All of them parse without warnings.
- Tested in practice: cues survive Final Draft (as Action lines) and plain-text export into QBook.

## Changed since the last update

This is the first STATUS.md. These are the changes on the working branch that have not reached the public `main` branch yet:

- `warn` now means a property of the cue, like `fade`. Tools and people use it to decide where a standby goes. The parser does not calculate that placement.
- Added the Phase 0 placeholder form `CUETYPE ():`. The short form `CUETYPE: text` is documented as tolerated but not portable, because it can clash with Fountain title-page lines such as `Title:`.
- Parsers now flag lines that look like cues but have a number they can't read. Before this, those lines were dropped without any message.
- CONTRIBUTING now names nmds, not meikr, as maintainer of Secuens.

## Open decisions for nmds

1. **Version number for the Phase 0 and `warn` changes.** (a) Release them as 0.9.2 with a changelog entry. (b) Fold them into 0.9.1, since it is still a draft. (c) Hold them for 1.0.
2. **When to merge `draft` into `main`.** (a) Now, so the public spec matches the parsers. (b) After the validators cover the new forms. (c) Together with the launch.
3. **Launch timing.** The launch plan (Ripples post, LinkedIn, Show HN, Fountain community) dates from May 2026 and there is no record that it went out. (a) Launch with the current draft. (b) Merge and version first, then launch. (c) Set a new date.
4. **CUETYPE declaration.** Allowing a script to list its cue types would make the short form reliable. (a) Keep it deferred past 1.0. (b) Specify it for 1.0, limited to theatre first.

## Known problems

- The public `main` branch is two spec revisions behind `draft`. Anyone reading on GitHub sees the old `warn` wording and no Phase 0.
- The changelog and the README still describe 0.9.1 as it was in April. The changes above are not recorded.
- The validators have no test cases yet for the Phase 0 form or the new "unreadable number" warning. Those behaviours work in the parsers, but no test checks them.
- Different tools may read the short form `LX: Dark` differently. Shared scripts should use `LX (): Dark`.
- `warn=30s` cannot become an automatic standby at the right moment, because Secuens carries no timing information. Whatever tool generates the calling script has to place the standby.

## Next steps

1. Decide the version number (decision 1), then update the changelog and README.
2. Add validator test cases for Phase 0 and the unreadable-number warning, in both languages.
3. Merge `draft` into `main`.
4. Launch: Ripples post, LinkedIn, Show HN, then the Fountain community.
5. Toward 1.0: the AI-assisted authoring reference (natural-language directions turned into Secuens cues, fully local), then the other future items (cue grouping, relationships, timeline).
