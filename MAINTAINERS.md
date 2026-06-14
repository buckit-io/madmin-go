# For maintainers only

## Responsibilities

Tag signed releases from the `buckit-io/madmin-go` repository following org release policy.

### Making new releases

Tag and sign your release commit:

```sh
git tag -s v3.0.0
git push origin v3.0.0
```

### Update version

Once a release has been made, update `libraryVersion` in `api.go` to the next version.

```sh
grep libraryVersion api.go
```

### Announce

Publish release notes at https://github.com/buckit-io/madmin-go/releases with highlights and changelog.

To generate changelog:

```sh
git log --no-color --pretty=format:'-%d %s (%cr) <%an>' <last_release_tag>..<latest_release_tag>
```
