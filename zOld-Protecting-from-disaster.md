On April 20, 2016, Stefano, Marco and Diego chatted on:
How to avoid ASO overload and/or massive xfer failures

Here's what can be considered a summary of a possible proposal.
But in the end we agreed not to add any development item at the moment,
in practice other then the known case of someone trying to flood T3_US_OSU
so far the system sort of works well enough in the mode "send all xfers to
FTS and hope it can deal with them".

In case the first step would be to setup an effort to monitor the situation,
have a couple scripts to hold tasks and black list sites by hand, and see if
we get convinced that more automation helps.

Discussion summary:

- need status flags by destination:
   - too many errors (E) [1]
   - too many files queued (Q) [2]


could collect E from FTS dashboard, Q from CouchDB.
Then fill one or two SSB columns with it

also a column for manual blacklisting (M)

- need to know this task is failing in ASO too much
    - Emilis' task status monitor will have this info (T)


actions:

if M: refuse new submissions (like now)

if T: hold this task until not T

if E: hold all tasks and refuse new submissions with this destination

if Q: hold all tasks with this destination


hold task could be implemented in various ways:

1. dagman hold (who does hold + release ? Emilis' task status monitor ?)
2. add a requirement in start(? match?) expression, so jobs stay idle in schedd untl can run


Issues:
what is problems are user specific ? Do we ban a destination
which would work for everybody else ? We need to get FTS dashboard
to classify errors as site/user. Will talk to Alejandro.

[1] when is E true ?
   e.g. >30% failure in last 4h with more then 500 failed jobs ?
   different threshold per site ?
   adapt threshold based on site history ?

[2] when is Q true ?
    is a global unique value sensible ?
    adapt based on site history ?
    set by hand ?

where/how do we run the scripts which populates SSB ?
Who is responsible ? How do we deal with failure/non-running... ?
Does TW/taks monitor do some sanity check ?


proposal: start with common, hardcoded limits and monitor. 