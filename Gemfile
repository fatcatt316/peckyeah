source "https://rubygems.org"

# This is the default theme for new Jekyll sites. You may change this to anything you like.
gem "minima", "~> 2.5"
# gem 'jekyll-theme-hyde', '~> 2.0'

# github-pages pins Jekyll 3.x; use Jekyll 4 directly for newer Ruby compatibility.
gem "jekyll", "~> 4.4"

# If you have any plugins, put them here!
group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-redirect-from"
end

gem "stringex", "~> 2.8", require: false

# Liquid 4 requires bigdecimal, which is no longer a default gem in Ruby 3.4+.
gem "bigdecimal"

# Had to add due to bug with Ruby 3 and Jekyll: https://github.com/jekyll/jekyll/issues/8523
gem "webrick", "~> 1.9"
