## Accessing non-BBC programmes and schedules

Override the `partner_pid` (-x) and optionally the `masterbrand` (-c) options:

<pre>
node nitro -p p01bn4s4 -x s0000004
There are 1340 entries in the download_history
.
* Programme Cache:
p01bn4s4 episode Video Unavailable  The Big Bang Theory : Series 6 : The Proton Resurgence
  0s S01E22/01 When Leonard and Sheldon find out that Professor Proton, the host of a TV science show...
  p00dj9hz (The Big Bang Theory)   p010kq1r (Series 6)   p01bn4s7 (vPID)
  channel4 @ 2014-11-05T17:54:07Z
</pre>

To get a schedule for a non-BBC channel, you need to specify a --linear service id:

<pre>
node nitro -g all -d tv -u -x s0000004 -l film4
There are 1340 entries in the download_history
.....
* Programme Cache:
p00ldhwq episode Video Available  The Negotiator : The Negotiator : Episode 1
  2h45m S01E01/01 No description
  p00ldhnl (The Negotiator)   p00ldhp7 (The Negotiator)   p00ldhwq (Episode 1)   p00ldhws (vPID)
  film4 @ 2016-06-19T22:20:00Z
p010dvw2 episode Video Available  Conspirators of Pleasure : Conspirators of Pleasure : Episode 1
  1h40m S01E01/01 No description
  p010dvrx (Conspirators of Pleasure)   p010gbbz (Conspirators of Pleasure)   p010dvw2 (Episode 1)   p010dvw4 (vPID)
  film4 @ 2016-06-20T01:05:00Z
p03y4pdy episode Video Available  BSL Zone: I've Unplugged
  30m S01E01/01 No description
  p03y4pdy (BSL Zone: I've Unplugged)   p03y4pf0 (vPID)
</pre>