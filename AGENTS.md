# Agent notes

- Posts are Markdown files in `content/blog/`. The file name is the slug and the post URL is `/blog/<slug>/`. Files whose names start with `_`, such as `_index.md`, are not synced posts.
- Posts are synced from the `site/blog/` folder of Camilo's private mdnotes repo, using `scripts/site-sync` there. Do not hand-edit a synced post here. Change it in mdnotes, then sync.
- A site sync PR should only add or update the approved post. Stop if it deletes, renames, or touches any other file; any removal needs Camilo's explicit approval.
- Front matter fields this site keeps: `title`, `date`, `description`, `tags`, `draft`, `lastmod`. The sync writes `updated` as `lastmod` and drops `heroImage`.
- "Views are my own." belongs only in the site footer text in `hugo.toml`. Never put it in a post.
- Build and check: `hugo --gc --minify`, with Hugo extended 0.171.2. Local preview: `hugo server -D`. The version in `.github/workflows/ci.yml` and the `HUGO_VERSION` build variable in Workers Builds must match.
- The PaperMod theme is vendored in `themes/PaperMod/`. Do not edit it.
- The default branch is `main`. Cloudflare Workers Builds deploys it.
- Open small PRs from a new branch. Never merge, force-push, deploy or delete branches. Camilo merges.
- Before asking for a merge, make sure the GitHub CI build and the Cloudflare Workers build are both green. Do not change Cloudflare or Wrangler settings. Only Camilo does.
