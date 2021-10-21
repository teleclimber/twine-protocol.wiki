# How can Twine be more Dev Friendly?

Currently, it's quite a lousy experience. Some gripes:

- Coming up with service and command IDs, and keeping them in sync on both sides
- Knowing what to do with messages received (Do I need to reply with payload? Is OK/Error enough? Etc...
- General messiness of the whole setup. Lots of "handleMessage" with switch cases, etc... A more typical system would look more like a HTTP router.
- Not sure if this is the result of all the messiness above, but I get confused between the two "sides".
- The lack of visibility into Twine makes it harder to use.

## Replace Command and Service IDs

I've thought that ids should be replaced with strings that completely identify the destination, like:

`host/appspace-status/subscribe-id`

The receiving side needs to register all their "routes" before they get called, but I don't think that's a problem.

```
twineClient.on("host/appspace-status/subscribe-id", function(){} )
```

(I wonder if having these "destination keys" means we can rethink how we generate ids? Like we could have a separate set of ids for each key? and reference the key + message_id?)

While the API uses strings, the protocol should turn these strings into ids using some clever technique. Like maybe on first use of the key, pass an id that tells the other side this is how this string will be referenced from now on.

## Hint At Handling With Strong Types

When creating a message, each different method (`Send`, `SendBlock`, ...) should return a message (if applicable) that has all the affordances that are appropirate, and none that are not.

We can push this further, by encoding in the message the expectations. That way the message delivered on the other side would have the types expected, and the receiver would know what to do. (Although, the only way to do this is for teh receiver to listen in a manner similar to sending:

```
t.onSentBlocked...
```

Or something like that. Maybe with some thought I can come up with proper names.

The idea is both sides should agree so that things fail fast if there is a mismatch.

### Pre-register all messages with details?

If sending and receiving messages is going to get more specific (as noted above), and if message receivers must register their listeners, maybe it makes sense to register sending keys? Or is that too burdensome?

One advantage would be runtime checks could pass/fail immediately. Each side could register their entire understanding of the messages they expect, their types, replies, etc... and if there is a mismatch anywhere then it's a fail. Teh protocol could support this "debug" mode by exchanging the expectations (registrations) of both sides and comparing.

However I worry that it would be burdensome, because it likely duplicates work (have to register, then have to actually listen / send).

### Properties for Handling Messages

- Replies:
  - Expect a payload reply
  - Expect OK/Error reply
  - Expect no reply (twine protocol automatically replies OK so sender can close)
- Expect Stay open / close fast? timeout?
  - (No, timeouts will cause problems. Instead just give visibility so devs can see unclosed messages pile up)
- Use as ref:
  - Expect ref sends from sender
  - Expect ref send from receiver
- Expect single use of key
  - (yes, but probably at the message receiver side, and probably only for ref messages, like `await m.on("done").once()` and `for await ( const refM of m.on("new-data").gen() )`) 

## Give Visibility Into Twine

Basically it should be possible to connect to twine (on one or both sides simultaneously) and see the messages, their state, etc...

The easiest way to implement this right now:
- each implementation can generate a list of messages and states (including closed messages? see below) and package them into a common format, probably JSON.
- Each implementation can return this data using whatever transport makes sense:
  - Go implementation: HTTP server
  - Deno: HTTP?
  - web: postmessage? or..? Can we try to make a devtools extension?
- Have a frontend that can connect to any of these sources (how? CORS?)
  - frontend should be able to display sent/received data in chronological order, or related like replies together, and refs could be together (tree form) etc...
- May need a "record" mode that keeps all messages (even after closed), maybe with the ability to start/stop recording?
- Do this all without using Twine itself.