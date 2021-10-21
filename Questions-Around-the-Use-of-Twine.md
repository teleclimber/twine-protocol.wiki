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