Welcome to the newcomer-training wiki!

1. [なぜ、JavaScript なのか？](https://github.com/NwHub/newcomer-training/wiki/%E3%81%AA%E3%81%9C%E3%80%81JavaScript%E3%81%AA%E3%81%AE%E3%81%8B%EF%BC%9F)

---

# node.js とは

---

## npm とは

- Node Package Manager の略。
- JavaScript 系のパッケージをインストールしたり、アンインストールしたり、更新したりするツール。
- 必要とするパッケージをインストールする際、依存するパッケージもまとめてインストールしてくれる。
- インストールしたパッケージは`package.json`に記載され、`npm install`で`package.json（package-lock.json）`を元に再構築してくれる。
- ライセンスは Artistic License。GPL に似ているが、改造版を再配布する際に名称変更が必要な点が異なる。
- npm パッケージを集めたリポジトリ (npmjs.com) が運営され、40 万ものパッケージが登録されている。
- Node についてくるので導入不要
- よく聞く`Yarn`も同じようなもの、npm と互換性がある。

### バッケージを構築

`npm install`を実行すると`package.json`に記載されている情報を元に構築する。

```shell
npm install
```

### バッケージをインストール

`npm install`にパッケージ名を指定すると指定したパッケージをインストールする。  
導入できるパッケージは 40 万以上[npmjs にあれば導入できる。](https://www.npmjs.com/package/prettier)

```shell
npm install `パッケージ名`
```

### Script に記載して実行
