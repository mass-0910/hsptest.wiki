# hsptestユーザマニュアル

hsptestは、HSP3で書かれたプログラムをテストするためのコマンドラインツールです。  
コマンドプロンプトやPowershellなどのシェルから使用できます。

## クイックスタート

まず、以下のようなテストスクリプトを作ってください。
```AngelScript
// test.hspの中身
#include "assertion.as"

#deffunc plus42 int x
    return x + 42

*test_routine
    assertEqual plus42(1), 45
    return
```
このテストスクリプトを実行するには、テストスクリプトが入っているフォルダに移動し、以下のコマンドを実行してください。
```shell
> hsptest -v
```
以下のようなテスト結果が出力されます。
```
================================= test session starts ===================================
HSP 3.6.0.7, hsptest 0.8
collected 1 tests

test.hsp::test_routine: FAILED at line 8 of test.hsp: Assertion was failed         [100%]

========================== 1 failed, 0 passed in 0.04 seconds ===========================
```

## 資料

- インストール方法
- 使い方ガイド
- hsptest開発者ドキュメント
- [ライセンス](https://github.com/mass-0910/hsptest/blob/main/LICENSE)

## バグ報告について

既知のバグはGitHubの[issue](https://github.com/mass-0910/hsptest/issues)にまとめてあります。  
また、hsptestのバグを見つけた際は、issueに内容を投稿していただければ幸いです。