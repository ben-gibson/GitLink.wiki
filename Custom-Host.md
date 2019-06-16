When your remote host is not supported out of the box the `Custom` host type can be used to configure the URLs `GitLink` generates by defining URL templates. This provides a great deal of flexibility and is the same mechanism used internally to generate the URLs for many of the supported hosts such as `GitHub`, `GitLab` and `Bitbucket`.

## URL Templates

When selecting the custom host type the following URL templates must be defined.

| Template | Example |Available Substitutions |
| ----------- | -------- | -------- |
| Commit | `{remote:url}/commit/{commit}` | `{remote:*}`, `{commit:*}`  |
| File at Commit | `{remote:url}/commit/{commit}/{file:path}/{file:name}#L{line:start}-L{line:end}` | `{remote:*}`, `{commit:*}`, `{file:*}`, `{line:*}`|
| File at Branch | `{remote:url}/blob/{branch}/{file:path}/{file:name}#L{line:start}-L{line:end}` | `{remote:*}`, `{branch}`, `{file:*}`, `{line:*}` |


## Substitutions

When creating the URL templates the following substitutions are available to you. 

**Note: Not all substitutions will be available in every template. Refer to the [templates section](#url-templates) for details.**

| Placeholder    | Description   | Example |
| -------------  | ------------- | ------------- |
| `{commit}`       | The complete hash of the commit. | `05fc48765f69d52aa229fc5edc3842ab3d9ff517` |
| `{commit:short}` | The first 6 characters of the commit hash.  | `05fc48` |
| `{branch}` | The branch.  | `master` |
| `{file:name}` | The selected file name.  | `GitLink.java` |
| `{file:path}` | The selected file path.  | `src/uk/co/ben_gibson/git/link` |
| `{line:start}` | The line selection start.  | `10` |
| `{line:end}` | The line selection end.  | `30` |
| `{remote:url}` | The full remote url.  | `https://example.com/ben-gibson/super-project` |
| `{remote:url:host}` | The remote url host.  | `https://example.com` |
| `{remote:url:path}` | The remote url path.  | `ben-gibson/super-project` |
| `{remote:url:path:n}` | A specific part of the remote url path starting at `0`.  | `super-project` |

## Examples

### File at branch

**Input**

* **Remote:** `https://custom.com/ben-gibson/GitLink`
* **Branch:** `dev`
* **file:** `src/uk/co/ben_gibson/git/link/Url/Factory/GitHubUrlFactory.java`
* **line:** `10`

**Template**

`{remote:url:host}/org/{remote:url:path:0}/project/{remote:url:path:1}/blob/{branch}/{file:path}/{file:name}#L{line:start}-L{line:end}`

**Output**

`https://custom.com/org/ben-gibson/project/GitLink/blob/dev/src/uk/co/ben_gibson/git/link/Url/Factory/GitHubUrlFactory.java#L10-10`

***

### File at commit

**Input**

* **Remote:** `https://custom.com/ben-gibson/GitLink`
* **commit:** `df5527bb3f249fc473caff64000be83f26971d93`
* **file:** `src/uk/co/ben_gibson/git/link/Url/Factory/GitHubUrlFactory.java`
* **line:** `10`

**Template**

`{remote:url}/blob/{commit:short}/{file:path}/{file:name}#L{line:start}-L{line:end}`

**Output**

`https://custom.com/ben-gibson/GitLink/blob/df5527/src/uk/co/ben_gibson/git/link/Url/Factory/GitHubUrlFactory.java#L10-10`