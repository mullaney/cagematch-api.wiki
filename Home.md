# Cagematch API

Welcome to the cagematch-api wiki!

## Dev notes:



## Dev Notes

To reset the db in production run (note you should only use this pre-launch):

```
heroku restart && heroku pg:reset DATABASE --confirm cage-match-api && heroku run rake db:migrate && heroku run rake db:seed
```

To reset the db in development simply use:

```
rails db:reset
```

### Setting the first admin

Be sure to change the email address in db/seeds.rb for the first admin the correct email address

Also remember to set process.env.FIRST_ADMIN_PASSWORD on your production server to the correct password before you seed. If you do not, you will want to log in immediately and change the password through the dashboard.