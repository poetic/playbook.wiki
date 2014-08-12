# Postgres

**Cloning a production database into your development database from heroku**

1. `heroku pgbackups:capture -a app-name`
2. ``curl -o latest.dump `heroku pgbackups:url -a app-name` ``
3. If using the poetic_dotfiles, run ``pgrestore db-name_dev latest.dump``
    If not, run `pg_restore --verbose --clean --no-acl --no-owner -h localhost -d db-name_dev latest.dump`

Now your development database will be populated with the latest on the heroku app you backed up.

**References**

[Importing and Exporting Heroku Postgres Databases with PG Backups](https://devcenter.heroku.com/articles/heroku-postgres-import-export)

# Mongodb