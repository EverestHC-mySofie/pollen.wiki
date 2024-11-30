## Moving to production

In development, it is convenient to be able to run Pollen and regular Rails requests inside the same processes. In production, though, you should probably run Pollen on dedicated instances.

To do so, you probably should:

* either disable regular Rails routes, for example using environment variables:

```ruby
Rails.application.routes.draw
  break if ENV['START_POLLEN'] == 'true' && ENV['STANDALONE_POLLEN'] == 'true'
end
```

* or run Pollen in its own Rails application loading only models used for authentication purposes, for example from an Engine or Railtie.

## Performances and throughput