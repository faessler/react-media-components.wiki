You want to contribute to the RMC project? Glad to see you here. We have only a few but important rules to follow.

## Creating Pull requests
For pull requests it's important that you write the title in the following pattern:
```txt
# schema
type(issue): description

# example
feat(#42): new Image prop to set formats directly when using the component
```
It's important because we autogenerate our [CHANGELOG.md](https://github.com/faessler/react-media-components/blob/main/CHANGELOG.md) from the commit messages. The merge strategy will squash all your commits together and use the PR title as commit message. See all possibilities for `type` in the [lob/generate-changelog docs](https://github.com/lob/generate-changelog#usage).

## Creating a release (maintainers only)
To create a release follow the following steps:
1. Checkout locally the branch you want to release from
1. Run `git pull`!!!
1. Run `npm run release:[major|minor|patch]` depending on the changes
1. Check if the [GitHub action](https://github.com/faessler/react-media-components/actions) runs properly without any errors
1. Check if the package gets published to the [npm registry](https://www.npmjs.com/package/react-media-components) correctly