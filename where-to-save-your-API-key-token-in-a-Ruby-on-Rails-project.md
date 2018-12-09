Starting from Rails 4.1, the default location for storage of secret API key/token is

`secrets.yml` in `config` folder

the normal format is as follows:

```yaml
default: &default  
    mapbox_token: pk.1111111111aaaaaaaaaaa.22222222222bbbbbbbbbbbb
development:  
  <<: *default
test:  
  <<: *default
production:  
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>

# Do not keep production secrets in the repository,
# instead read values from the environment.
```

In your `.html.erb` file, when you want to use the api key/token stored in `secrets.yml`, use:

```ruby
<%= Rails.application.secrets.mapbox_token %>
```