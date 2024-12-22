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

Pollen instances car run behind an HTTP load balancer without additional configuration. On each instance, the pubsub events triggered by Redis and not matching an active stream will simply be discarded. You should ensure the load balancer will allow long running HTTP connections, that is, does not define a short value for timeout. If you expect high traffic, keep in mind that the max number of concurrent connections is limited. You may consider using high-throughput reverse proxies, such as HAProxy, with a multitier (level 4 - level 7) setup.

## Throughput and capacity planning

A single Pollen server instance on a single CPU core can handle thousands of concurrent connections. The upper limit depends on several factors, such as the computational power of your CPUs or the available network bandwidth per instance. The peculiarities of your use cases, such as the average duration of your connections, the number of events and the size of payloads you push to the streams, may also influence the overall throughput.

There are two main parts to consider when doing capacity planning for Pollen. When a client opens a connection to Pollen, the request hits a Puma worker that handles the user authentication. Once the user has been authenticated, the request is hijacked by Pollen's Rack middleware, that forwards the network socket to an event loop.

It means that you should choose the number of Puma workers & threads according to the expected number of **new** connections expected every minute. You should keep the time spent to authenticate the user to a low value, in the ~20 ms target.

You should also keep the number of Puma threads to a low value, in the 1 - 3 span, to avoid them to compete with the event loop for CPU time.


