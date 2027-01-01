# amootoovaloo.github.io

Source of [amootoovaloo.github.io](https://amootoovaloo.github.io), the personal website of Arrykrishna Mootoovaloo.

## Preview locally

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open http://127.0.0.1:4000; pages refresh automatically when you save a file.

## Publish

Push to `master`; the site updates within a couple of minutes.
Every push also checks the links between the site's own pages, and the deploy stops if one is
broken. Once a month a second check tries every link to another site, and GitHub emails you
about any that fail (Actions → Check external links).

## Where the facts live

Jobs, degrees, skills, software, publications, talks and visits are in `_data/` (one YAML file
each), and the pages are built from them. My CVs are built from the same files, so a fact
changes in one place, here, and the website stays the reference.
