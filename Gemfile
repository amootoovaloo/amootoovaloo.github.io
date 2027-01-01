source "https://rubygems.org"

# The site is built by GitHub Actions (.github/workflows/pages.yml) with the
# same Jekyll version as a local build, so what you preview is what deploys.
gem "jekyll", "~> 4.4"

# Needed for `jekyll serve` on Ruby 3+.
gem "webrick", "~> 1.8"

# Checks the built site for broken links (.github/workflows): not needed to build it.
group :test do
  gem "html-proofer", "~> 5.0"
end
