# Local development

To develop locally all that is required is a recent version of Node.js (available [here](https://nodejs.org/en/)).

Install dependencies: `npm install`

Run unit tests: `npm test`

The project is written entirely in TypeScript. This is to improve IDE integration and allow for type checking when consumed by other TypeScript projects. Any contributions should also be written in TypeScript whenever possible.

# Bugs

Bugs should be reported through the [Issues](https://github.com/IBM/graphql-schema-bindings/issues) interface in GitHub.

Bug fixes should be submitted as a [Pull Request](https://github.com/IBM/graphql-schema-bindings/pulls) where it will be reviewed and merged by a project admin.

# Running Examples

If you are making changes to the `graphql-schema-bindings` code and want to test the changes on one of the examples, you will need to install your local directory to and uninstall `graphql` from the example.

From the example directory run:

```
npm uninstall graphql
npm install ../../
```

# Admins

## Publish process

Here outlines the process for publishing new changes to the project.

1. Merge a change into master: review and evaluate the PR, ensure all tests are passing and test coverage is acceptable, and determine the impact level of the change (major | minor | patch)*.
2. Pull the latest master into your local clone.
3. Run `npm version <impact level>` (e.g. `npm version patch` for bug fixes)
4. Push the version change to the master branch.
5. Add a new release to GitHub via the [Releases UI](https://github.com/IBM/graphql-schema-bindings/releases) or directly [here](https://github.com/IBM/graphql-schema-bindings/releases/new). Make sure to include patch notes about the new changes since the last release.
6. Do a sanity check and make sure all tests are passing and everything is up to date on your local clone.
7. Run `npm publish` to update the package on npm OR notify an admin with npm write access to publish the new version for you.

*A major change is an API breaking change, a minor change is addition of new features, and a patch change is bug fixes (as a general guideline).

Note that it may not always be necessary to create a new version after every change. If several bug fixes are expected in a short time period then they may be bundled into a single release.