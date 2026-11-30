# Contributing

Thank you for contributing to Absinthe. We'd love to see your issues and pull
requests. These guidelines apply to every repository in the
[absinthe-graphql](https://github.com/absinthe-graphql) organization.

If you're creating a pull request, please consider these suggestions:

Fork the repository you want to change (for example `absinthe`,
`absinthe_plug`, `absinthe_phoenix`, or `absinthe_relay`), then clone it:

    git clone git@github.com:your-username/<repository>.git

Install the dependencies:

    mix deps.get

Make sure the tests pass:

    mix test

Make your change. Add tests for your change. Make the tests pass:

    mix test

Before pushing, run the same checks CI runs:

    mix format
    mix deps.unlock --check-unused
    mix hex.audit

Push to your fork (preferably to a non-`main` branch) and open a pull request
against the repository's `main` branch.

Make sure your pull request title follows the
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
specification, for example `fix: handle empty variables`. We squash-merge, so
the title becomes the commit message, and it drives our release notes and
version bumps. A required check enforces this.

We'll review and answer your pull request as soon as possible. We may suggest
some changes, improvements, or alternatives. Let's work through it together.

Some things that will increase the chance that your pull request is accepted:

* Write tests.
* Include `@typedoc`s, `@spec`s, and `@doc`s
* Try to match the style conventions already present (and Elixir conventions,
  generally).

To report a security vulnerability, please don't open an issue or pull request.
See our [security policy](https://github.com/absinthe-graphql/.github/blob/main/SECURITY.md) instead.

Thanks again for helping!
