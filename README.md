# DDEV Apache Solr for TYPO3 — `release-13.2.x`

> **All documentation lives on `main`.**
> See the [`main` branch README](https://github.com/TYPO3-Solr/solr-ddev-site/blob/main/README.md) for contributor onboarding, workshop preparation, project structure, addons, backend modules, etc.
>
> **Only difference on this branch:** the DDEV project is named **`solr-13.2`** (URLs are `https://solr-13.2.ddev.site/…`).
>
> **Check this branch out into its own directory and open it as a separate IDE project** — a `main` and a `release-13.2.x` checkout cannot live in the same folder. Clone with an explicit target path, for example:
>
> ```bash
> git clone -b release-13.2.x git@github.com:TYPO3-Solr/solr-ddev-site.git ~/PhpstormProjects/solr-ddev-site.13.2
> cd ~/PhpstormProjects/solr-ddev-site.13.2
> ddev start
> ```
>
> Maintainers typically use this layout for parallel checkouts:
>
> ```
> ~/PhpstormProjects/solr-ddev-site.main    # main branch       → DDEV name: solr-ddev-site
> ~/PhpstormProjects/solr-ddev-site.13.2    # release-13.2.x    → DDEV name: solr-13.2
> ```
>
> Both DDEV projects can then run simultaneously, each with its own containers and URLs.

## Keep this branch up to date

`ddev clone` sets `https://github.com/TYPO3-Solr/…` as `upstream` automatically on first clone (for both `solr-ddev-site` and `packages/ext-solr`). Pull upstream changes regularly to stay in sync with `release-13.2.x`:

```bash
git pull --rebase upstream release-13.2.x
cd packages/ext-solr && git pull --rebase upstream release-13.2.x
cd ../../
ddev start
```

> **Linear history:** EXT:solr* repositories use a linear history — always `git rebase`, never `git merge`.

## Debugging with Xdebug

`ddev xdebug on` works as DDEV ships it. `ddev dbgp-proxy on` additionally lets PHPStorm and
Claude Code debug side by side through a DBGp proxy in the web container; `ddev dbgp-proxy off`
reverts it. On this branch the proxy listens on `127.0.0.1:9132` (PHPStorm → Settings → PHP →
Debug → DBGp Proxy, IDE key `PHPSTORM`), so it runs next to `main` on `9140`. See
[Xdebug & DBGp](Documentation/Xdebug-DBGp.md).

## Apache Solr 10

The Solr containers are built from `packages/ext-solr/Docker/SolrServer`. Once EXT:solr `release-13.2.x` moves to Apache Solr 10 ([ext-solr#4903](https://github.com/TYPO3-Solr/ext-solr/pull/4903)), the volumes written by Apache Solr 9 do not start anymore. Start with empty volumes and reindex:

```bash
ddev solr:clean:ddev-site
ddev start
```
