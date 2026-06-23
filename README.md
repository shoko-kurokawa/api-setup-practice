# api-setup-practice

## 概要

COACHTECH 教材 Tutorial 11-1「API開発環境の構築と疎通確認」で作成した成果物です。
API開発専用のプロジェクトをセットアップし、「Hello World」レベルの疎通確認を行いました。

## 使用技術

- PHP 8.x
- Laravel 10.x
- REST API（JSONレスポンス）
- Postman（動作確認）

## 学んだこと

- API（Application Programming Interface）とは、アプリケーション同士が通信するための仕組みで、Web認証とは異なりTokenを発行することで認証する仕組み。
- APIは通常JSON形式でデータを返す。
- API開発の動作確認ツールとしてPostmanを利用することができる。

## 動作確認

- まずはPostmanを起動し、以下URLのをGETメソッドで送信します。ステータスコード「200 OK」と共に、{"message": "Hello, API!"}というJSONが返ってくることを確認します。
- ブラウザで以下のURLにアクセスしてください。{"message": "Hello, API!"}というJSONが返ってくることを確認します。
- URL: http://localhost/api/hello
