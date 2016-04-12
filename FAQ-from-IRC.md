This is a collection of frequently asked questions and answers.

Mostly envisioned to be used on #varnish (irc.linpro.no) irc channel to make things more smooth.

### When do we get HTTP/2?

"Soon."

Officially we're aiming for 5.0 on September 15th 2016.


### When do we get TLS in Varnish?

There are no plans to add native SSL/TLS in Varnish. Use a terminating proxy (like Hitch or HAProxy) and hand the traffic back to Varnish using the PROXY protocol.



