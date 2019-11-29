Welcome to the phoenix_liveview_sample wiki!

[ここ](https://hexdocs.pm/phoenix_live_view/installation.html#content)読んでる

# deployメモ
```bash
$ heroku create --buildpack "https://github.com/HashNuke/heroku-buildpack-elixir.git"
$ heroku buildpacks:add https://github.com/gjaldon/heroku-buildpack-phoenix-static.git
```

```bash:今回はパス
$ heroku addons:create heroku-postgresql:hobby-dev
```


```config:elixir_buildpack
# Erlang version
erlang_version=22.0

# Elixir version
elixir_version=1.8.1

# Always rebuild from scratch on every deploy?
always_rebuild=false

# Export heroku config vars
config_vars_to_export=(DATABASE_URL)

# A command to run right after compiling the app
post_compile="pwd"
```

```config:Procfile
web: mix phx.server
```

```bash
$ mix phx.gen.secret
xxx
$ heroku config:set SECRET_KEY_BASE="xxx"
```