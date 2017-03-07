## `db/schema.rb`がconflictしたとき
```
bundle exec rails db:migrate:reset
```

## 起動コマンド
```
bundle exec rails s -b 0.0.0.0
```

## テストデータ挿入
```
bundle exec rake sample_data:generate
```

## いろいろ確認
```
rails console 
```
- Problem.count

## rubocop走らせたい
```
bundle exec rubocop -a
```
これをやると、修正できる問題は自動で直してくれる。

## カラム追加したいな
```
rails generate migration Addカラム名Toテーブル名 カラム名:型名
```
- https://joppot.info/2014/05/23/1430
- http://qiita.com/ihatov08/items/7a33c532884d1fab6f0d