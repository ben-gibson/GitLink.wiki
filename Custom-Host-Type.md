To provide the most flexibility when your remote host type is not supported a `Custom` host type was added. By using this type you can configure the remote URL `GitLink` will generate by providing URL templates.

## Substitutions.

When creating the URL templates the following substitutions are available to you.

| Placeholder    | Description   |
| -------------  | ------------- |
| `{commit}`       | The complete hash of the commit.  |
| `{commit:short}` | The first 6 characters of the commit hash.  |
| `{branch}` | The branch.  |
| `{file:name}` | The selected file name.  |
| `{file:path}` | The selected file path.  |
| `{line}` | The selected line number.  |