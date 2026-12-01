# 编辑器扩展

通用的编辑器宿主。安装后主程序出现「编辑器」Tab。

- 编辑器本身是扩展（kind=editor）。
- HTML 编辑器是它的插件（kind=editor-plugin，独立安装）。
- 未安装编辑器扩展时，HTML 阅读器只能阅读。
## 1.1.0

- 编辑器 Tab 改为项目库：只记录项目路径，点击项目在独立窗口打开。
- 项目窗口复用 HTML 阅读器窗口并直接进入编辑模式；没有 HTML 编辑器插件时只读。
- 与 HTML 阅读器/HTML 编辑器插件联动。

## 1.1.1

- HTML 编辑器缓存 301。

## License

GPL-3.0-only。完整许可证见 [LICENSE](LICENSE)。
