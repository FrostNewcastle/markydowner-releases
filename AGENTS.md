# MarkyDowner releases: notes for agents

Read `README.md` first. House rules and the platform: chalice-hub `AGENTS.md`.

<!-- gitchalice:start -->
## GIT-CHALICE (our git)

- **This repo:** `ssh://git.chalice.systems/blackchalice/markydowner-releases.git` (remote `origin`; port 2222 comes from the
  `git.chalice.systems` block in `~/.ssh/config`). Push: `git pull --rebase && git push origin main`.
- **GIT-CHALICE is the main git.** GitHub is only a mirror it overwrites on every push: never push to GitHub and
  never point `origin` back at it (a stray GitHub push is rescued into a `rescued/...` branch and the owner is alerted).
- **No deploy on push** (none (release files)): pushing only stores the code.
- **Deploy branches are push-protected:** without the right, push a branch and ask the owner to merge.
- **Everything else** (setting up a computer, cloning, creating a repo with `new-repo.sh`, access and teams,
  error messages): chalice-hub [`GITCHALICE.md`](../chalice-hub/GITCHALICE.md).
<!-- gitchalice:end -->
