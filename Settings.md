# 設定

- プログラムコードを設定する必要がある。

## firebase プロジェクトの指定

- `src/main.js`

```
const config = {
  apiKey: '',
  authDomain: '',
  databaseURL: '',
  projectId: '',
  storageBucket: '',
  messagingSenderId: ''
}
```

## ホストの指定

- `src/components/GoogleSignin.vue`
  - Googleサインイン時、特定のホストでないとログインできないページのデモ用

```
{
  provider: firebase.auth.GoogleAuthProvider.PROVIDER_ID,
  customParameters: {
    hd: '' // domain     
  }
}
```

例えば以下のように指定する。

```
hd: 'sample.co.jp'
```