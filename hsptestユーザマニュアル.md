hsptestは、HSP3で書かれたプログラムをテストするためのコマンドラインツールです。  
コマンドプロンプトやPowershellなどのシェルから使用できます。

***
テストスクリプトは以下のように書くことができます。
```
// test.hspの中身
#include "hsptest_assertion.as"

#deffunc plus42 int x
    return x + 42

*test_routine
    assertEqual plus42(1), 45
    return
```
このテストスクリプトを実行するには、テストスクリプトが入っているディレクトリに移動し、以下のコマンドを実行してください。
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

- [インストール方法](https://github.com/mass-0910/hsptest/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95)
- [クイックスタート](https://github.com/mass-0910/hsptest/wiki/%E3%82%AF%E3%82%A4%E3%83%83%E3%82%AF%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88)
- [使い方ガイド](https://github.com/mass-0910/hsptest/wiki/%E4%BD%BF%E3%81%84%E6%96%B9%E3%82%AC%E3%82%A4%E3%83%89)
- hsptest開発者ドキュメント（制作中...）
- [ライセンス](https://github.com/mass-0910/hsptest/blob/main/LICENSE.md)

## バグ報告について

既知のバグはGitHubの[issue](https://github.com/mass-0910/hsptest/issues)にまとめてあります。  
また、hsptestのバグを見つけた際は、issueにバグの内容を投稿していただければ幸いです。