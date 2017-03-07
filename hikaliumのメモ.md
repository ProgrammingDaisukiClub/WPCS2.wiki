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