## Using Mihari with GitHub Actions

The following is an example of a GitHub Actions workflow to run Mihari.

```yml
name: Mihari searches

on:
  schedule:
    - cron: "0 1 * * *"
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Ruby 3.0
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.0"
      - name: Build
        run: |
          sudo apt-get -yqq install sqlite3 libsqlite3-dev libpq-dev libmysqlclient-dev
          gem install -N pg mysql2
          gem install -N mihari
      - name: Run Mihari
        env:
          CENSYS_ID: ${{ secrets.CENSYS_ID }}
          CENSYS_SECRET: ${{ secrets.CENSYS_SECRET }}
          DATABASE: ${{ secrets.DATABASE }}
        run: |
          mihari censys QUERY
          mihari shodan QUERY
```