## admin権限付与
例：idが1のユーザーに対してadmin権限を付与する場合
```
dc exec app bundle exec rake admin_role:grant\[1\]
```