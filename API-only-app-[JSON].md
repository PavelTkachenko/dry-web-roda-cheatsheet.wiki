# For Umbrella projects
Remove `dry-view` and `flash` plugins from `apps/main/system/your_app_name/web.rb` and add `json` plugin.

```ruby
  # apps/main/system/your_app_name/web.rb
  # ...

  plugin :csrf, raise: true
  plugin :error_handler
  plugin :multi_route
  plugin :json

  # ...
```
## Notes
[Roda JSON plugin docs](http://roda.jeremyevans.net/rdoc/classes/Roda/RodaPlugins/Json.html)


