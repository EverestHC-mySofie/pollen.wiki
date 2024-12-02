## Moving to production

In development, it is convenient to be able to run Pollen and regular Rails requests inside the same processes. In production, though, especially if you expect high traffic, you should probably run Pollen on dedicated instances.

To do so, you probably should:

* either disable regular Rails routes, for example using environment variables:

```ruby
Rails.application.routes.draw
  break if ENV['START_POLLEN'] == 'true' && ENV['STANDALONE_POLLEN'] == 'true'
end
```

* or run Pollen in its own Rails application loading only models used for authentication purposes, for example from an Engine or Railtie.

Pollen instances car run behind an HTTP load balancer without additional configuration. You should only ensure the load balancer will allow long running HTTP connections. On each instance, the pubsub events triggered by Redis and not matching an active stream will simply be discarded.

## Throughput

A single Pollen server instance on a single CPU can handle tens of thousands concurrent connections. The upper limit depends on several factors, such as the computational power of your CPUs or the available network bandwidth per instance. The peculiarities of your use cases, such as the average duration of your connections, the number of events and the size of payloads you push to the streams, may also influence the overall throughput.

There are two main parts to consider when doing capacity planning for Pollen. When a client opens a connection to Pollen, the request hits a Puma worker then is hijacked by Pollen's Rack middleware, that forwards it to an event loop. The authentication takes place during the first step.



