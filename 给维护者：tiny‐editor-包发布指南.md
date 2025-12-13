## 手动发布

```shell
pnpm i
pnpm build:lib
cd packages/fluent-editor/dist
npm publish
```

## 自动发布

打 `v*` 开头的 tag，会自动发布 `@opentiny/fluent-editor`，版本号从 `packages/fluent-editor/package.json` 中的 `version` 获取。

- 如果版本号带 `alpha/beta/rc`，比如：`v4.0.0-beta.0`，那么发布时会带上对应的 `--tag` 标记，并发布对应的版本
- 如果不带任何标记，比如：`v3.25.0`，那么会发布 latest 版本，并自动生成 `Release Notes`

打 tag 的方式（记得提前修改 `package.json` 中的 `version`）：

```shell
git tag -a v3.25.0 -m "release v3.25.0 xxx"
git push origin v3.25.0
```

本地执行以上命令后，会自动跑流水线发布版本。
