# dotfiles

## Brewfileの管理

インストールしたパッケージは `Brewfile` で管理している。

### 何かインストールしたときのフロー

```bash
# 1. パッケージをインストール
brew install <package>
# or
brew install --cask <cask>

# 2. Brewfileを更新
brew bundle dump --force --file=~/.dotfiles/Brewfile

# 3. 差分を確認して、依存ライブラリ等の不要なものを削除
#    意図して入れたものだけを残し、用途コメントを追加する
cd ~/.dotfiles
git diff Brewfile

# 4. コミット
git add Brewfile
git commit -m "brew: add <package>"
```

### 環境を再現するとき（新しいMacなど）

```bash
brew bundle install --file=~/.dotfiles/brew/Brewfile
```

### Java 17 と http-server のセットアップ

シェルで mise を有効にしてから実行する。Node.js をまだ設定していない場合は、先に `mise use --global node@24` を実行する。

```bash
mise use --global java@17 npm:http-server@14.1.1
mise exec -- java -version
mise exec -- http-server --version
```

既存環境では `mise which java` と `mise which http-server` で実行先を確認してから、不要になった Homebrew 版を削除する。

### 注意点

- `brew bundle dump` は依存ライブラリも出力するため、dump後は差分を確認して不要なものを取り除く
- 新しく追加したパッケージには必ず用途コメントを書く
- 依存ライブラリ（`libpng` 等）はセクション `Dependencies` にまとめて残しておく