# frozen_string_literal: true

source 'https://rubygems.org'

plugin "bundler-multilock", "~> 2.0"
return unless Plugin.loaded?("bundler-multilock")

gemspec

lockfile do
    gem 'activerecord', '~> 8.1'
end

# rubocop:disable Bundler/DuplicatedGem
lockfile 'Gemfile.rails-7.1.lock' do
  gem 'activerecord', '~> 7.1.0'
end

lockfile 'Gemfile.rails-7.2.lock' do
  gem 'activerecord', '~> 7.2.0'
end

lockfile 'Gemfile.rails-8.0.lock' do
  gem 'activerecord', '~> 8.0.0'
end

lockfile 'Gemfile.rails-8.1.lock' do
  gem 'activerecord', '~> 8.1.0'
end
# rubocop:enable Bundler/DuplicatedGem

gem 'rake', '~> 13.0'
gem 'rspec', '~> 3.12'
gem 'sqlite3', '~> 2.0'

# Should match the version in .codeclimate.yml
gem 'rubocop', '~> 1.56.3'
gem 'rubocop-performance'
gem 'rubocop-rails'
gem 'rubocop-rake'
gem 'rubocop-rspec'

gem 'ruby-lsp-rails'
gem 'ruby-lsp-rspec', require: false

gem 'guard', '~> 2.18'
gem 'guard-rspec', '~> 4.7'
gem 'guard-rubocop', '~> 1.5'



gem 'simplecov', '~> 0.22.0'
