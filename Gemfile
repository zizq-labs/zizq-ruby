# frozen_string_literal: true

source "https://rubygems.org"

gemspec

group :development, :test do
  # Utility
  gem "rake", "~> 13.4"
  gem "irb", "~> 1.18.0"
  # For local testing with fibers
  gem "async", "~> 2.37"
  # Testing
  gem "minitest", "~> 6.0"
  gem "webmock", "~> 3.26"
  gem "timecop", "~> 0.9"
  gem "activejob", ">= 7.0"
  # Code formatter
  gem 'syntax_tree', '~> 6.3.0'
  # Code profiler
  gem "vernier", "~> 1.10"
  # YARD dependencies (for docs)
  gem "rack"
  gem "rackup"
  gem "webrick"
  gem "yard"
end

# Type checking, kept in its own group so CI's test matrix can skip it with
# BUNDLE_WITHOUT=typecheck. steep pulls in ffi (via listen and rb-inotify),
# whose precompiled gems cap the Ruby version they accept, so a newly
# released Ruby can fail to install it before ffi catches up.
group :typecheck do
  gem "rbs-inline", "~> 0.14"
  gem "steep", "~> 2.0"
end
