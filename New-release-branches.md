
### Create the git branch

On a local workstation repository (assuming `bolt/docs` is configured as a git remote called "upstream")
```
git checkout -b release/X.Y master
git push --set-upstream upstream release/X.Y
```

### Add Algolia crawler version key

Update the `site` branches `web/versions.json` [file](https://github.com/bolt/docs/blob/site/web/versions.json) and edit, commit & push. e.g.:

```
[
  {
    "version": "2.2",
    "url": "https://docs.bolt.cm/2.2/"
  },
  {
    "version": "3.0",
    "url": "https://docs.bolt.cm/3.0/"
  },
  {
    "version": "X.Y",
    "url": "https://docs.bolt.cm/X.Y/"
  }
]
```

### Create server work tree

On the web server in the site root directory, create the new version work tree and run the `deploy-docs` script:

```
git worktree add var/versions/X.Y release/X.Y
deploy-docs
```


