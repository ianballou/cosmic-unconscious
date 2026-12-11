---
name: ruby-rails
description: Ruby on Rails conventions and patterns for Foreman ecosystem projects
---

# Ruby / Rails Patterns

## Testing
- Ecosystem standard: Minitest (not RSpec) for most tests
- Per-project command invocations live in each project's .goosehints
  (foreman, katello) -- do not duplicate them here

## Rails Console
- From the foreman directory: `bundle exec rails console`

## Common Patterns
- Factories use FactoryBot: `FactoryBot.create(:katello_repository)`
- Fixtures live alongside test files or in test/fixtures/
- Concerns are used heavily for shared model behavior
- Scoped search is used for index/search endpoints

## Gotchas
(Add entries here as discovered)
