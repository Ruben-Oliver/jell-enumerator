# Jell-Enumerator
Enumerate valid usernames on a target Jellyfin host based on response timing

## Summary
While I was messing around in OWASP ZAP, I noticed that login attempts with a valid username have a meaningfully different response time to invalid usernames.

On my own local host:

*Invalid/Non-existent username yields a ~3ms response time, Valid/Existing username yielded a ~85ms response time*


On a remote host:

*Invalid/Non-existent username yields a ~23ms response time, Valid/Existing username yielded a ~250ms response time*

The local host was a Jellyfin Docker container on my NAS one hop away.
The remote host was my friends Jellyfin Docker container. It's important to note this remote host is in the same city as myself, and is *not* behind any kind of proxy (e.g CloudFlare). This means I am lacking testing against hosts that are *very* remote, such as in different countries, and a situation like this might introduce unexpected response times that throw off the statistics.

Both tested instances were running the latest version of Jellyfin available via Docker (at the time of writing, v10.11.5).

This PoC will collect baseline response times for *likely* invalid usernames and determine their median. Then it will attempt logins using a wordlist of usernames (measuring multiple response times for each candidate username), and if a usernames median response time is over 3 standard deviations of the baseline threshold it is considered a likely valid username.

## Impact
This issue allows remote unauthenticated attackers to enumerate valid usernames via a timing side-channel at the authentication endpoint (`/Users/authenticatebyname`). This does not directly lead to compromising an account, but it greatly reduces the effort an attacker would have to put in to gain access assuming valid usernames are found and may enable targeted attacks if/when combined with other exploits.
## Usage
```
usage: jell-enumerator.py [-h] -w WORDLIST -u URL [-v]

Jell-Enumerator

options:
  -h, --help            show this help message and exit
  -w WORDLIST, --wordlist WORDLIST
                        Path to the username wordlist (single username per line)
  -u URL, --url URL     Base URL of the host (e.g https://jellyfin.com or http://192.168.0.100:8096 - Make sure to include schema (and port if applicable)
  -v, --verbose         Verbose mode
```

### Example on local host
`./jell-enumerator.py -u "http://192.168.1.100:8096" -w wordlist.txt`
### Example on remote host
`./jell-enumerator.py -u "https://stream.jellyfininstance.com" -w wordlist.txt`

Verbose mode (`-v`) will print out individual response times for requests, as well as information about the baseline median and threshold for valid usernames.

## Technical Notes
The `Authorization` header sent with each request is required for our login attempts to reach the authentication pipeline, but at this stage of the login process none of its contents are validated. I'm not personally sure if they're actually validated for the sake of authentication at any point at all...? It may just be for analytics to populate the JellyFin admin dashboard with helpful device identifiers.

## Notes
In theory, it would be possible to enumerate a valid username and then bruteforce a password reset PIN and gain access to an account. I tried to implement this but very quickly realised that bruteforcing the search space (8 hex digits) is infeasible over the network. There may be some other way to exploit known usernames outside of a password bruteforce but I'm yet to think of one.

It is still interesting to note that the password reset PIN submission form allows unlimited attempts (and for some reason returns a 404 when the code is wrong...?), so theoretically this bruteforce is possible but probably not worth anyone's time or resources.