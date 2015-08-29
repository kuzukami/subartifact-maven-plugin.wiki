情報基盤開発Javaミニツール 2015
=====
情報基盤開発でのJava開発で利用するミニツールです。
別々のレポジトリで管理すると管理上の面倒が発生するような小さいツールを束ねて運用します。

 リリース方法
-----
以下いずれかA,Bの方法を使う

#スナップショットリリース(for eclipse)
1. java-mini-projects プロジェクト  
 右クリック Run As Maven Build ...  
Goals: deploy

#本番リリース(for eclipse)

いくつかのプラグインが動作しないため、mavenを直接インストールして利用する。

1. maven をインストールする。
2. eclipseにmavenを認識させる。  
こことか[http://stackoverflow.com/questions/22853621/eclipse-m2eclipse-not-working],
ここ[]
3. eclipse より、 プロジェクト右クリック Run As Maven Build ...  
認識させたmavenを指定。  
Goals: release:prepare release:perform  
Environment: variable *JAVA_HOME*, value => *java_home* という変数を作る。起動時の jreパスを指定。

既存プロジェクトの取り込み方法
----

既存のプロジェクトが存在する場合は、

git add remote 
git rebase master