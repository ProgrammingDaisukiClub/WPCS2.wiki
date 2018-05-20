### ブランチの運用

基本的にすべてのPull Requestはmasterにマージする。  
ブランチ名には`<username>/<feature|fix>_xxx`といった付け方をするのを推奨。

### Pull Requestのレビューについて

自動テストがパスし、最新のmasterを取り込んでいて、1人以上のレビュアーのApproveが必要な設定になっている。
レビュアーを指定しなければApproveを出すことができないので注意。