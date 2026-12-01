# Jesse Cusack and the Ocean Cascades Group

Visit **[jessecusack.github.io/website-new](https://jessecusack.github.io/website-new)** 🚀

_Built with [Lab Website Template](https://greene-lab.gitbook.io/lab-website-template-docs) 1.4.1_

## Preview

```sh
brew install ruby@3.4
export PATH="$(brew --prefix ruby@3.4)/bin:$PATH"
bundle config set --local path vendor/bundle   # first time only
bundle install                                 # first time only
bundle exec jekyll serve --livereload          # http://localhost:4000
```

Restart the preview after editing `_config.yaml`.

## Where things live

| What | File |
| --- | --- |
| Site title and footer links | `_config.yaml` |
| Homepage | `index.md` |
| Group members, including interests and education | `_members/` (one file each), photos in `images/team/` |
| Research projects, gallery, contact | `research/index.md`, `gallery/index.md`, `contact/index.md` |
| Publications | from ORCID (`_data/orcid.yaml`), plus extras in `_data/sources.yaml` |

Don't edit `_data/citations.yaml`; it is generated. GitHub updates it on each push and weekly. To update it locally:

```sh
uv run --python 3.11 --with-requirements _cite/requirements.txt python _cite/cite.py
```
