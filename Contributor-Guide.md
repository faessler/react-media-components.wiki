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
