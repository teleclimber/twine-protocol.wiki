# Q: Handling errors

Scope: if twine is used to provide bidirectional updates between a frontend and a server.

So if the server is generating data to send down, say as a ref message in response to the frontend requesting updates on a process, and the server runs into an error. How to handle?

In particular I'm thinking the server would use `sendForget` to expedite things, although not sure that makes a difference.

- Ideally Frontend probably needs to know it's not getting all updates because the server is running into problems
- Depending on the type of data sent, server and frontend could continue working, or quit altogether.

If sending a time series data (like updates on progress 3% completed, 6% completed) then maybe it's not a big deal if one fails.

But if the message sent is in any way meaningful (like "finished, proceed to next step"), then a failure notice should be sent down.

### What mechanism to use to send error?

Do we `sendError` on the message being referenced (the parent)? Or do we send a different message?

Maybe sending error on referenced mesage would work fine? Then it's just a matter of receiving it and making sense of it.

# Q: do we really have to send OK/error after reply with payload?

Currently, after receiving a reply that includes a payload, Twine mandates that an acknowledgement is sent back: OK or error message.

I forgot to do this in one of my handlers which has the effect of leaving the message id in the message registry.

But the question really is:

- Is it really necessary?
- What would the sender do with an error?
- Should this be configurable (`replyForget`)?
- if configurable, how does the receiver know they must must/not reply?

Regarding this question and the one above, I wonder if we can generalize:

- Server should notify frontend if it fails to send data that matters.
- Frontend should not notify server if a failure occurs on frontend.

The core principle here is that the frontend depends on the server, but the server does not depend on the frontend.

This is a generalization and there can be exceptions of course: 

- It may be beneficial for the server to receive an error if the data it sent down is uninterpretable. This would allow the server to log the problem very close to its source (as opposed to piecing together frontend logs with backend logs).