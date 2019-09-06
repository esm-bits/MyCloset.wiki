## アプリ開発する際の注意点

- RN0.60で導入された[auto linking](https://github.com/react-native-community/cli/blob/master/docs/autolinking.md)は、androidでは使えない
  - ReactNativeNavigationがauto linkingにandroidのみ未対応なため、androidに関してはmanual linkingを行う
  - iosに関してはcocoa経由のauto linkingが動くので、`yarn add`したあとに`yarn pod-install`すれば自動でauto linkingされる(Podfile.lockに差分が出ます)
- エラーのスタックトレースがおかしい
  - 多分ReactNativeNavigationの影響だと思うのですが、JS部分で何かエラーが出た場合に、まともなスタックトレースがでないです
  - 原因は調査中
  - Debug RemoteしてChromeでデバッガーを開くと、出ているコンソールログからエラーが特定できたりするので当面はそれでしのぐ