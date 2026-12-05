source "https://rubygems.org"
# Hello! This is where you manage which Jekyll version is used to run.
# When you want to use a different version, change it below, save the
# file and run `bundle install`. Run Jekyll with `bundle exec`, like so:
#
#     bundle exec jekyll serve
#
# This will help ensure the proper Jekyll version is running.
# Happy Jekylling!
# gem "jekyll", "~> 4.3.2"
# This is the default theme for new Jekyll sites. You may change this to anything you like.
# gem "minima", "~> 2.5"
# If you want to use GitHub Pages, remove the "gem "jekyll"" above and
# uncomment the line below. To upgrade, run `bundle update github-pages`.

ruby '3.3.4'

gem "github-pages"
gem "just-the-docs"

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
gem 'tzinfo', '>= 1', '< 3'
gem 'tzinfo-data'

# Performance-booster for watching directories on Windows.
# Optional: wdm 0.1.1 doesn't build on Ruby 3.x, and Jekyll works without it.
# Opt in with `bundle config set --local with windows_watch`.
group :windows_watch, optional: true do
  gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw, :mswin]
end

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem
# do not have a Java counterpart.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]

gem 'jekyll-redirect-from'
gem 'jekyll-mentions'
gem 'jekyll-feed'
gem 'jekyll-avatar'
gem 'jekyll-remote-theme'
gem 'jekyll-readme-index'
gem 'jekyll-paginate'
gem 'jekyll-optional-front-matter'
gem 'jekyll-include-cache'
gem 'jekyll-github-metadata'
gem "minimal-mistakes-jekyll"
gem 'jekyll-seo-tag'
gem 'jekyll-sitemap'