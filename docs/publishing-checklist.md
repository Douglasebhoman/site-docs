# Publishing Checklist

Eleventy generates most of the surfaces that used to be updated by hand. This page lists what is left: the manual steps for each kind of change, in one place. The [Content Guide](content-guide.md) explains how to edit each file.

Work on a branch, preview with `npm start`, and run both checks before merging:

```bash
npm run build
bash scripts/drift-check.sh
```

## Publish a blog post

Generated for you: the blog index (featured post, series navigation, article grid), the "Latest writing" strip on the work page, previous and next links on neighbouring posts, and the post's sitemap entry.

Manual steps:

- [ ] Create `blog/posts/your-post-slug/index.html` with the front matter in [Content Guide: Adding a blog post](content-guide.md#adding-a-blog-post).
- [ ] Add the card image named in `cardImage` to `assets/images/`. A missing image does not fail the build. It shows as a broken image on every card.
- [ ] Add the share image named in `ogImage`, if it is a new file.
- [ ] Set `publishDate` in the form `September 25, 2026`. A date in any other form fails the build.
- [ ] Set `part` to the post's number in the series. The series tag, the title suffix and the previous and next links come from it.
- [ ] Raise the published essay count in `index.html` by one: the hero stat "Published essays" and the "Published essays on documentation systems" metric card. Both are `data-count` values written by hand.
- [ ] Check `blog/index.html` for any hand-written "Coming next" card that names this post, and remove or update it.
- [ ] Check `index.html` for any carousel item or card that names a specific part.
- [ ] Preview the post, the blog index, the work page and `/sitemap.xml` locally.
- [ ] Commit: `feat: publish Part NN, Post Title`.
- [ ] Merge, then [verify the deployment](deployment.md#verifying-a-deployment).

## Publish a post that was committed as a draft

- [ ] Remove `draft: true` from the post's front matter.
- [ ] Set `publishDate` and `cardDate` to the real publication date.
- [ ] Work through every step in [Publish a blog post](#publish-a-blog-post).

## Add a page that is not a blog post

- [ ] Create the page.
- [ ] Add its URL and date to the hand-written entries in `sitemap.njk`.
- [ ] Add Open Graph tags and a share image. See `scripts/og/README.md`.
- [ ] Add the Cloudflare Web Analytics snippet immediately before `</head>`, copied from an existing page such as `services/index.html`, unless the page must not be counted. If what is counted changes, update "What this website counts" in `privacy/index.html` and its "Last updated" date.
- [ ] If it belongs in the footer, add it to `_includes/partials/site-footer.njk`. If it belongs in the navigation, add it to the nav on every top-level page.
- [ ] If it should be in the homepage command palette, add an item to `cmdItems` in `index.html`. See [JavaScript: Command palette](javascript.md#command-palette).

## Remove or rename a page

- [ ] Remove or update its hand-written entry in `sitemap.njk`. The sitemap must not list a URL that returns 404.
- [ ] Search for links to the old URL: `grep -rn "old-path" --include="*.html" --include="*.njk" .`

## Add or remove a portfolio piece

- [ ] Edit the card in `work/index.html`. See [Content Guide: Updating the work page](content-guide.md#updating-the-work-page).
- [ ] Resequence every `work-full-card-num` and rebalance `data-reveal` and `data-reveal="1"`.
- [ ] Update the piece count wherever it appears: the work page hero headline and stat, the work page meta, Open Graph and Twitter descriptions, the homepage hero stat, the homepage "Facts" metric card, the "All six portfolio pieces" line in the homepage social proof section, and the "Six live projects" description of the **View selected work** item in `cmdItems` in `index.html`.
- [ ] Update the homepage selected work grid, if the piece appears there.
- [ ] Add or remove its entry in `sitemap.njk`, if it has its own URL on `douglasebhoman.com`.

## Change the audit price or packages

Buttons do not show a price. The price, currently €1,500, appears on the price blocks, in statistics and in page descriptions. Most pages write it as `&euro;1,500`, and the audit page descriptions write it as `€1,500`, so search for both.

- [ ] Find every instance: `grep -rnE "(&euro;|€)1,500" --include="*.html" --include="*.njk" .` Today this finds 18.
- [ ] `index.html`: hero stat, the "Facts" metric note, the audit price, the social proof figure, the final CTA price, meta description and `og:description`.
- [ ] `services/index.html`: hero statistic, hero card, price block, the FAQ question and answer, meta description.
- [ ] `audit/index.html`: price block, meta description, `og:description` and `twitter:description`.
- [ ] `work/index.html`: the line above the audit button.
- [ ] If the scope or delivery time changes, check the audit copy in `_includes/partials/health-check.njk` and the second and third typewriter snippets in `twSnippets` in `index.html`.
- [ ] Update LinkedIn (Experience entry and Featured description) to match.

## Change availability

- [ ] `index.html` hero badge (`.hero-badge`).
- [ ] The footer availability line (`.f-avail`) in `_includes/partials/site-footer.njk`. This one file covers every page that has the site footer.
- [ ] "Limited availability" notes in both audit sections of `index.html`.

## Change the booking link

- [ ] Find every instance: `grep -rn "calendly.com/douglas-douglasebhoman" --include="*.html" .`
- [ ] Update each one, including `_includes/partials/site-footer.njk`, `_includes/partials/health-check.njk`, the nav button in `_includes/layouts/post.html` and the **Book the Documentation Audit** item in `cmdItems` in `index.html`. Add `--include="*.njk"` to the search to find the partials.

## Add a new claim about experience, clients or results

- [ ] Confirm the claim links to something a reader can check.
- [ ] If an old claim is being retired, add its wording to the pattern list in `scripts/drift-check.sh`.

## Change the site documentation

- [ ] Follow [Maintaining These Docs](maintaining-these-docs.md).
- [ ] If the docs header, sidebar or the top of the Deployment page changed, retake the screenshot used on the Site Documentation card on the homepage and work page. Follow [Site documentation card screenshot](https://github.com/Douglasebhoman/douglasebhoman.github.io/blob/main/scripts/og/README.md#site-documentation-card-screenshot) in the website repository.
