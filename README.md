# Lightning Homebrew Tap

Lightning 的 Homebrew Tap（macOS Apple Silicon）。Cask 由 [Lightning](https://github.com/xuwenbolan/Lightning) 的发布流程在每次正式发布后自动更新，请勿手工修改。

```bash
brew tap xuwenbolan/tap
brew install --cask lightning
```

应用内置更新器负责后续更新（Cask 声明了 `auto_updates true`）。卸载并清理数据：`brew uninstall --zap --cask lightning`。
