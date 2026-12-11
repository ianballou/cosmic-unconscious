---
name: katello-testing
description: Katello test patterns, factories, and conventions
---

# Katello Testing

## Running Tests
Command invocations live in the katello project .goosehints -- the single
source of truth. All rake/rails commands run from the sibling foreman/
directory.

## Test Organization
- Model tests: test/models/katello/
- Controller tests: test/controllers/katello/api/v2/
- Action tests: test/actions/katello/
- Factories: test/factories/
- Fixtures: test/fixtures/

## Patterns
- Uses Minitest, not RSpec (for most tests)
- Factories use FactoryBot: FactoryBot.create(:katello_repository)
- Controller tests inherit from ActionController::TestCase
- Action tests stub Pulp interactions

## Gotchas
(Add entries as discovered)
