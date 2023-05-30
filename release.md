## Release

目前手动发布

- 执行 `rm -rf node_modules && npm i`，如果有 `.lock` 文件，最好删除后进行安装，确保 `node_modules` 目录是最新的。
- 执行 `npm run test` 确保测试用例通过。
- 按照语义化版本修改 `package.json` 版本号，bugfix 升级小版本，新功能添加升级中间的版本号。
- 在项目根目录下执行：

```bash
$ npm publish
# 如果是 next 版本
$ npm publish --tag next
# 如果是 beta 版本
$ npm publish --tag beta
```