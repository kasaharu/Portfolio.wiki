# Deployment

- Firebase hosting にデプロイしている

```shell
$ yarn ng deploy
```

## Tag
- package.json でバージョンをあげる
```
$ git commit -m "release: vx.y.z"
$ git push origin master
$ git tag -a vx.y.z -m "vx.y.z"
$ git push origin tags/vx.y.z
```