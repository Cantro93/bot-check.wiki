# API

## `class Botcheck`

Contains your BotCheck configuration and all information needed for traffic control.

> NOTE: Type definitions written in entries below are only for explanational purposes.

### `Botcheck` object constructor `new Botcheck(time: number, css: String)`

Creates new BotCheck instance

#### `time`

Interval after which new verification will be required and old entry may be removed.

#### `css`

Put CSS style for BotCheck page here. Only following selectors should be used:

- `body`
- `p`
- `a`
- `form`
- `input[type=radio]`
- `input[type=submit]`
- `*`

### `Botcheck.auth(req: http.incomingMessage, data: String, https: boolean) : {state: "accept" | "reject" | "do_auth", body: String}

Ask for verification. Should be called whenever request is received.

#### `req`

This should be the same request that was received in `http.Server`'s `request` event listener.

#### `data`

Body of client's request that may contain form data. Pass if you receive POST request.

#### `https`

Should be `true` if server is using HTTPS and `false` if it is using HTTP. Used in HTML form generation.

#### `state`

This tells what to do with request. If it is equal to `"accept"`, it comes from human client, if `"reject"`, it comes from bot and if it is equal to `"do_auth"`, the returned `body` property's content should be sent to client to perform verification

#### `body`

If `state` is `"do_auth"`, this property contains HTML document with form to be sent to client. Otherwise, it contains empty string.