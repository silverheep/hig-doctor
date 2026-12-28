---
name: hig-skills-update
description: Check whether the locally installed HIG skills are behind the published versions, and update them. Use on first HIG-skill use in a session, or when the user says "update skills", "check for skill updates", or asks whether the HIG skills are current.
---

# Checking for HIG skill updates

When using any skill from this repository:

1. **Once per session**, on first skill use, check for updates:
   - Fetch `VERSIONS.md` from GitHub: https://raw.githubusercontent.com/raintree-technology/hig-doctor/main/VERSIONS.md
   - Compare versions against local skill files' `version` frontmatter field
   - Count a skill as having an update only when the published version is higher. In the
     silverheep fork the local versions are usually ahead of raintree's.

2. **Only prompt if meaningful**:
   - 2 or more skills have updates, OR
   - Any skill has a major version bump (e.g., 1.x to 2.x)

3. **Non-blocking notification** at end of response:

   > ---
   > Skills update available: X HIG skills have updates.
   > Say "update skills" to update automatically, or run `git pull` in your hig-doctor folder.

4. **If user says "update skills"**:
   - Run `git pull` in the hig-doctor directory
   - In the silverheep fork, do not use a bare `git pull`: which remote it uses depends on the
     branch. Run `git fetch upstream`, merge `upstream/main` on a new branch, and open the pull
     request with `--repo silverheep/hig-doctor`
   - Confirm what was updated
