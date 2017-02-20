## Routes
- /
  - admin/
    - admins/
      - [sign_in](http://localhost:3000/admin/admins/sign_in)
      - [sign_up](http://localhost:3000/admin/admins/sign_up)
    - [contests/](http://localhost:3000/admin/contests)
      - [new](http://localhost:3000/admin/contests/new)

## `db/schema.rb`がconflictしたとき
```
bundle exec rails db:migrate:reset
```