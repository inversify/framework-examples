# Live chat

A small chat API built with the Hono adapter. Clients subscribe to a channel and receive its messages as [server-sent events](https://inversify.io/framework/docs/ecosystem/sse/).

Messages aren't stored, so only clients subscribed to a channel when a message is sent receive it.

## What it shows

- Building a Hono app from a `Container` with `InversifyHonoHttpAdapter`.
- Injecting a service into a controller.
- Sharing state between requests with a service in singleton scope.
- Streaming events with `@SsePublisher()` and `SseStream`.

## Run it

From the root of the repository:

```bash
pnpm install
pnpm run --filter "@inversifyjs/example-live-chat" build
node packages/examples/001-live-chat/lib/esm/index.js
```

The server listens on http://localhost:3000.

Subscribe to the `general` channel:

```bash
curl -N http://localhost:3000/channels/general/messages
```

Then send a message from another terminal:

```bash
curl -X POST http://localhost:3000/channels/general/messages \
  -H 'Content-Type: application/json' \
  -d '{"sender":"alice","content":"hello"}'
```

The first terminal prints the message:

```
event: message
data: {"sender":"alice","content":"hello"}
```

## Where to start reading

1. [`src/index.ts`](./src/index.ts) binds the classes and starts the server.
2. [`src/controllers/ChannelController.ts`](./src/controllers/ChannelController.ts) defines the two endpoints.
3. [`src/services/ChannelService.ts`](./src/services/ChannelService.ts) keeps the open streams of each channel and sends messages to them.
