### Werckerについて

http://www.wercker.com/

WerckerとGitHubを連携してプッシュ毎に自動テストを行っている。

### 実行コマンド

`wercker.yml`に設定、実行されるコマンドが書かれている。

主なテストコマンドは以下の通り。

* bundle exec rubocop
* npm run lint
* bundle exec rake test
* bundle exec rspec