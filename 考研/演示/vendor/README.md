# 随仓库分发的第三方库

19–26 号演示使用下列库。文件放在仓库内，页面离线也能加载；版本、来源与 SHA-256 以 [manifest.json](manifest.json) 为准，`python3 check.py --site` 会校验文件是否与清单一致，并拒绝未登记的文件。

| 库 | 版本 | 文件 | 许可证 | 使用页面 |
|---|---|---|---|---|
| Vue 3 | 3.5.47 | `vue.global.prod.js` | MIT，见 [LICENSE-vue.txt](LICENSE-vue.txt) | 19、21、24、25 |
| D3.js | 7.9.2 | `d3.min.js` | ISC，见 [LICENSE-d3.txt](LICENSE-d3.txt) | 20、22、23、26 |
| Chart.js | 4.6.3 | `chart.umd.js` | MIT，见 [LICENSE-chart.js.md](LICENSE-chart.js.md) | 22 |

## 升级或新增

1. 从 npm 官方发布包取得对应版本的 `dist` 文件，替换或加入本目录，并附上该版本的许可证文件。
2. 在 `manifest.json` 中更新版本、来源和文件的 SHA-256。
3. 执行 `python3 check.py --site` 与 `npm run test:browser`。

只收录 MIT、ISC、BSD 等宽松开源许可证的库；自定义许可证的库不要放进公开仓库。
