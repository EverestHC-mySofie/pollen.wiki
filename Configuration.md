Pollen configuration is split in three parts:
* the [common](#common) configuration contains parts you'd like to share between the server and controller
* the [server](#server) configuration
* the [controller](#controller) configuration

The defaults provided in the `common` section can be overridden in the `controller` and `server` sections.

The configuration usually takes place in a Rails initializer.

## Common

The common configuration defines the following properties:

* `channel_prefix`: the Redis pubsub channel the server will subscribe to, and the client will publish to. Defaults to `'pollen:streams'`.
* `owner_class`: the model "owning" the streams. This class is used for authentication. Defaults to `'User'`.
* `redis`: the Redis client used to subscribe and publish messages

### Example

```ruby
Pollen.common.configure do |c|
  c.channel_prefix "my_app:streams"
  c.owner_class "AccessToken"
  c.redis Redis.new(url: "redis://127.0.0.1:6379")
end
```

## Server

The server configuration can overrides the common configuration and defines these additional properties:

* `authenticate`: a block, proc or lambda returning the stream's owner instance, such as a user or an authentication token, or `nil`. Used to authenticate the client application requesting the stream based on data provided in the HTTP request.
* `concurrency`: the number of event loops to spawn. Defaults to `1`.
* `heartbeat`: the interval between two heartbeats events, in seconds. Defaults to `5`.
* `route_regexp`: the regexp the server uses to decide whether it should route a request to the Pollen server. Defaults to `%r{^/pollen/streams/(#{Pollen::ServerConfiguration::UUID_REGEXP})}`.

### Example

```ruby
Pollen.server.configure do |c|
  c.authenticate do |request, env|
    AccessToken.valid.find_by(token: TokenExtractor.from(request))
  end
  c.concurrency 2
  c.heartbeat 30
  c.route_regexp %r{^/my_app/streams/(#{Pollen::ServerConfiguration::UUID_REGEXP})}
end
```
## Controller

The controller configuration can overrides the common configuration and defines these additional properties:

* `retention`: the time the Stream instances should be left in database. Used by the `pollen:prune_streams` rake task. Defaults to `24.hours`.

### Example

```ruby
Pollen.controller.configure do |c|
  c.retention 1.hour
end
```
