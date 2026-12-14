# frozen_string_literal: true

source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

branch = ENV.fetch "SOLIDUS_BRANCH", "main"

gem "solidus", github: "solidusio/solidus", branch: branch

# The `solidus_frontend` gem is deprecated and isn't expected to have major
# version updates after v3.2.
if branch >= "v3.2"
  gem "solidus_frontend"
elsif branch == "main"
  gem "solidus_frontend", github: "solidusio/solidus_frontend", branch: branch
else
  gem "solidus_frontend", github: "solidusio/solidus", branch: branch
end

gem "json", "< 3"

# Needed to help Bundler figure out how to resolve dependencies,
# otherwise it takes forever to resolve them.
# See https://github.com/bundler/bundler/issues/6677
rails_version = ENV.fetch("RAILS_VERSION", "8.0")
gem "rails", "~> #{rails_version}.0"

# Provides basic authentication functionality for testing parts of your engine
gem "solidus_auth_devise"

gem "state_machines", "~> 0.6.0"

case ENV["DB"]
when "mysql"
  gem "mysql2"
when "postgresql"
  gem "pg"
else
  sqlite_version = (Gem::Version.new(rails_version) < Gem::Version.new("7.2")) ? "~> 1.4" : "~> 2.0"

  gem "sqlite3", sqlite_version
end

gemspec

# Use a local Gemfile to include development dependencies that might not be
# relevant for the project or for other contributors, e.g. pry-byebug.
#
# We use `send` instead of calling `eval_gemfile` to work around an issue with
# how Dependabot parses projects: https://github.com/dependabot/dependabot-core/issues/1658.
send(:eval_gemfile, "Gemfile-local") if File.exist? "Gemfile-local"
