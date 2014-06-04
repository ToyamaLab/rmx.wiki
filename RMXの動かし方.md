予め、RMXサーバ上の自分のディレクトリにソースコードを用意しておく。  
`./src/main/resources`の中に各種設定ファイルが格納されているので、コンパイル前に設定しておく。  
自分で作成したプラグインを試す場合は、`./src/main/java/plugins`の中にjarファイルを格納する。  

RMXを動かす際には、sudoコマンドを用いて以下のコマンドを実行する。  
```
gradle compileJava  
gradle run
```

コマンド実行後、メールをRMXサーバに送信することで、RMXによる処理が行われる。