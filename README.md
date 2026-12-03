# NulogyGraphqlApi

## Intent

Help Nulogy applications be compliant with the [Standard on Error-handling in GraphQL](https://trello.com/c/N5cHt4Gp/7-error-handling-in-graphql-apis).

## Installation

Add this line to your application's Gemfile:

```ruby
gem "nulogy_graphql_api"
```

And then execute:

    $ bundle install

Or install it yourself as:

    $ gem install nulogy_graphql_api

## Usage

#### Developing

- [Receiving Requests](#receiving-requests)
- [Error Handling](#error-handling)
- [Types](#types)
  - [UserErrorType](#usererrortype)
  - [UUID](#uuid)
- [Schema Generation](#schema-generation)
- [Node Visibility](#node-visibility)

#### Testing

- [RSpec helpers](#rspec-helpers)
  - [Test helpers](#test-helpers)
  - [Custom matchers](#custom-matchers)


#### Receiving Requests

Given that you have already defined your GraphQL `Schema` you can receive requests by defining a controller action and execute the params by calling the `NulogyGraphqlApi::GraphqlExecutor`.

 - Remember to configure your routes to include the controller action.
 - We called the action `execute` in the example below, but you can call it whatever makes more sense for your app.

```ruby
module MyApp
  class GraphqlApiController < ApplicationController
    include NulogyGraphqlApi::ErrorHandling

    def execute
      NulogyGraphqlApi::GraphqlExecutor.execute(
        params,
        context,
        Schema,
        NulogyGraphqlApi::TransactionService.new
      )
    end
  end
end
```

#### Error Handling

The `NulogyGraphqlApi::ErrorHandling` concern rescues from any unhandled `StandardError`. If you need to log errors before the response is sent to the client you can override the `render_error` method.

```ruby
module MyApp
  class GraphqlApiController < ApplicationController
    include NulogyGraphqlApi::ErrorHandling

    def render_error(exception)
      MyApp::ExceptionNotifier.notify(exception)

      super
    end
  end
end
```

### Types

#### UserErrorType

This type provides a way of returning end-user errors. You can find more details about this error handling strategy in [this document](https://docs.google.com/document/d/19JBm3gKfn0poxo07fg9rSy5iJ2N9cf3NjuVp0xQnXPQ/edit?usp=sharing).

```ruby
module MyApp
  class CreateEntity < GraphQL::Schema::Mutation
    field :entity, MyApp::EntityType, null: false
    field :errors, [NulogyGraphqlApi::Types::UserErrorType], null: false

    def resolve(args)
      entity = create_entity(args)

      {
        entity: entity,
        errors: extract_errors(entity)
      }
    end

    def extract_errors(entity)
      entity.errors.map do |attribute, message|
        {
          path: path_for(attribute),
          message: entity.errors.full_message(attribute, message)
        }
      end
    end
  end
end
```

#### UUID

This type provides a way of returning UUID values.

```ruby
module MyApp
  class EntityType < GraphQL::Schema::Object
    field :id, NulogyGraphqlApi::Types::UUID, null: false
  end
end
```

### Schema Generation

There is a Rake task to generate the `schema.graphql` file. You need to provide the `schema_file_path` and the schema class so that the task can detect breaking changes and generate the file. If you don't have a schema file because it's your first time generating it then the rake task will just create one for you in the path provided.

```ruby
namespace :graphql_api do
  desc "Generate the graphql schema of the api."

  task :generate_schema => :environment do
    schema_file_path = MyApp::Engine.root.join("schema.graphql")
    schema = MyApp::Namespace::To::Schema

    NulogyGraphqlApi::Tasks::SchemaGenerator
      .new(schema_file_path, schema)
      .write_schema_to_file
  end
end
```

### RSpec helpers

Add this to your `spec_helpers.rb` file:

```ruby
require "nulogy_graphql_api/rspec"
```

Then you can include helpers and matchers as in:

```ruby
RSpec.configure do |config|
  config.include NulogyGraphqlApi::GraphqlMatchers, graphql: true
  config.include NulogyGraphqlApi::GraphqlHelpers, graphql: true
end
```

#### Test helpers

The `execute_graphql` helper execute GraphQL operations directly against the provided schema. This is how it can be used:

```ruby
RSpec.describe MyApp::Graphql::Query, :graphql do
  let(:schema) { MyApp::Schema }

  it "returns an entity" do
    entity = create(:entity)

    response = execute_graphql(<<~GRAPHQL, schema)
      query {
        entity(id: "#{entity.id}") {
          id
        }
      }
    GRAPHQL

    expect(response).to have_graphql_data(
      project: {
        id: entity.id
      }
    )
  end
end
```

The `request_graphql` helper issues a POST request against the provided URL. This is how it can be used:

```ruby
RSpec.describe MyApp::Graphql::Query, :graphql, type: :request do
  it "returns 401 Unauthorized given an unauthenticated request" do
      gql_response = request_graphql(url, <<~GRAPHQL, headers: { "HTTP_AUTHORIZATION" => nil }, user: default_user)
        query {
          entities {
            id
          }
        }
      GRAPHQL

      expect(response.status).to eq(401)
      expect(gql_response).to have_graphql_error("Unauthorized")
    end
end
```

#### Custom matchers

Use `have_graphql_data` for checking the response `data`.

```ruby
expect(response).to have_graphql_data(
  project: {
    id: entity.id
  }
)
```

Use `have_graphql_error` for matching exactly on the response `errors`. <br/>
The match succeeds when the `errors` array contains a single entry with the specified message.

```ruby
expect(response).to have_graphql_error("Error message")
```

Use `include_graphql_error` for matching inclusively on the response `errors`. <br/>
The match succeeds when the `errors` array includes an entry with the specified message.

```ruby
expect(response).to include_graphql_error("Error message")
```

## Development

Ruby is pinned in `mise.toml` (also read by CI's `ruby/setup-ruby`). Run `mise install`, then `bin/setup` to install dependencies. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To test against all supported versions of Rails run `bundle exec appraisal install` and then run `bundle exec appraisal rake`.

## Contributing

We treat this project as an internal "open source" project. Everyone at Nulogy is welcome to submit Pull Requests.

### Submitting Pull Requests

The Directly Responsible Individual (DRI) for this project is Daniel Silva.

1. Create a Pull Request. Its title must follow [Conventional Commits](https://www.conventionalcommits.org/) (see [Commit messages](#commit-messages)).
1. The [CI](.github/workflows/ci.yml) workflow runs RuboCop and RSpec against every supported Rails version. It must pass before merging.
1. Notify the #project-nulogy-graphql-api Slack channel to get a review from the DRI.
1. Squash-merge the PR once it's approved. The squashed commit message is the PR title, so make sure the title describes the change for the changelog.

Don't edit `CHANGELOG.md` or `lib/nulogy_graphql_api/version.rb` by hand. The release process updates both.

### Commit messages

Commits on `main` drive the next version number and the changelog, so they must follow [Conventional Commits](https://www.conventionalcommits.org/): `<type>[optional scope][!]: <description>`.

| Commit | Version bump | In changelog? |
| --- | --- | --- |
| `fix: ...` | patch (`5.0.0` → `5.0.1`) | yes |
| `feat: ...` | minor (`5.0.0` → `5.1.0`) | yes |
| `feat!: ...`, `fix!: ...`, or any commit with a `BREAKING CHANGE:` footer | major (`5.0.0` → `6.0.0`) | yes |
| `perf: ...`, `revert: ...` | patch | yes |
| `docs:`, `chore:`, `ci:`, `test:`, `refactor:`, `build:`, `style:` | none | no |

### Releasing a new version

Releases are automated by [release-please](https://github.com/googleapis/release-please). The configuration is in [`.github/workflows/release.yml`](.github/workflows/release.yml), `release-please-config.json` and `.release-please-manifest.json`, which records the last released version.

1. **Release PR.** On every push to `main`, release-please reads the conventional commits since the last release. If any of them call for a release, it opens a PR titled `chore(main): release X.Y.Z`, or updates the one already open. That PR bumps `lib/nulogy_graphql_api/version.rb`, updates `.release-please-manifest.json`, and adds a section to `CHANGELOG.md`. Let it accumulate changes until you're ready to ship.
2. **Polish (optional).** Edit `CHANGELOG.md` on the release PR's branch to reword or add context to the generated notes. Later pushes to `main` regenerate the PR, so make these edits just before merging.
3. **Release.** Merge the release PR. release-please then tags `vX.Y.Z` and creates a GitHub release. The workflow's `publish` job checks out that tag, builds the gem, and pushes it to [RubyGems](https://rubygems.org/gems/nulogy_graphql_api) with [trusted publishing](https://guides.rubygems.org/trusted-publishing/).

Trusted publishing uses a short-lived OIDC token from GitHub Actions instead of a stored API key. RubyGems only accepts it from the `release.yml` workflow running in this repository's `rubygems` GitHub environment, which is configured as a trusted publisher on the gem's RubyGems page. If you rename the workflow file or the environment, update the trusted publisher on rubygems.org to match, or publishing will fail.

**To change the next version manually**, for example to force a major release, add a `Release-As: X.Y.Z` footer to a commit on `main`:

```sh
git commit --allow-empty -m "chore: release 6.0.0" -m "Release-As: 6.0.0"
```

**If publishing fails** after the tag is created, fix the cause and re-run the failed `publish` job from the Actions tab. It rebuilds from the same tag.

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

## Code of Conduct

Everyone interacting in the NulogyGraphqlApi project's codebases, issue trackers, chat rooms and mailing lists is expected to follow the [code of conduct](https://github.com/nulogy/nulogy_graphql_api/blob/master/CODE_OF_CONDUCT.md).

