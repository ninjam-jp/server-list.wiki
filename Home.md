

## 開発環境の構築

- [Node.js](https://nodejs.org/en/) JavaScript 処理系
    - 付属するパッケージ管理の `npm` で、web関連のライブラリをまとめた環境構築を簡単に行える。
- [Git](https://git-scm.com/) バージョン管理
    - Gitについて詳しいチュートリアル [サルでもわかるGit入門](http://www.backlog.jp/git-guide/)
- [GitHub](https://github.com/) ソフトウェア開発プロジェクトのための共有ウェブサービス (※要アカウント作成)
    - [GitHub Desktop](https://desktop.github.com/) GitHub と連携して Git を使うためのデスクトップアプリ
- テキスト Editor いずれか一つ ... Atomの起動速度が不満なら他を検討。但し、プラグインを入れすぎると重たくなるのはどれも同じ。
    - [Atom](https://atom.io/) GitHub制
    - [Brackets](brackets.io) Abobe制
      日本語ファイルが utf-8 しか扱えない。メニューが初期で日本語対応と、導入が比較的容易。フロントエンドの開発に特化ならお勧め。
    - [VisualStudioCode](https://code.visualstudio.com/) Microsoft制
      内部は atomと同じ [electron](http://electron.atom.io/) 起動が早い
- エディタの設定(推奨するプラグイン)
    - Git連携機能 --
      Gitを別途インストールしたうえで、PATH等の設定をする必要があり。
      エディタからGitの操作を行いたい場合は、Bracketsのプラグインが解り易い。
    - Markdown の preview 機能 --
      README等の記述に用いるGitHub標準が Markdown書式なので、あると便利。
    - minimap -- 標準でなければプラグインに大抵ある。


### Windowsでのパッケージ管理を使った環境構築方法

- [Chocolately](https://chocolatey.org/) を導入しておくと、サイトを探してインストールといった手間がかからない

#### Chocolatey のインストール

管理者でPowerShellを開く
```powershell
iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))
```

PATH設定を済ませた後、管理者コンソールから
```cmd
> choco install nodejs
> choco install git
> choco install github
> choco install atom
> choco install brackets
> choco install visualstudiocode
```

## ワークフロー

TODO: ファイル編集からデプロイ(GitHubへ反映、サーバへの公開)迄の一連の手順を自動化する為の方法を書く
