# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=tor-ip-database) Tor IP Database

The IP addresses of Tor exit nodes and relays, updated daily. The list covers IPv4 and IPv6, and you can download all of it here for free, with no account.

## Download

**Updated December 31, 2026**

| File | What's in it | Size |
| --- | --- | --- |
| [`tor-ipv4.txt`](https://github.com/internetdata/tor-ip-database/releases/latest/download/tor-ipv4.txt) | 6,257 IPv4 ranges, one CIDR per line | 105 KB |
| [`tor-ipv6.txt`](https://github.com/internetdata/tor-ip-database/releases/latest/download/tor-ipv6.txt) | 2,803 IPv6 ranges, one CIDR per line | 82.9 KB |
| [`tor-exit-ipv4.txt`](https://github.com/internetdata/tor-ip-database/releases/latest/download/tor-exit-ipv4.txt) | 705 IPv4 ranges of exit nodes alone, one CIDR per line | 11.9 KB |
| [`tor-exit-ipv6.txt`](https://github.com/internetdata/tor-ip-database/releases/latest/download/tor-exit-ipv6.txt) | 479 IPv6 ranges of exit nodes alone, one CIDR per line | 13.2 KB |
| [`tor_ip_v1.csv.gz`](https://github.com/internetdata/tor-ip-database/releases/latest/download/tor_ip_v1.csv.gz) | The full database as a gzipped CSV, 8,973 rows | 78.3 KB |
| [`tor_ip_v1.mmdb`](https://github.com/internetdata/tor-ip-database/releases/latest/download/tor_ip_v1.mmdb) | The same rows as an MMDB, to look up an IP address | 852 KB |

These links always give you the latest files. The [releases page](https://github.com/internetdata/tor-ip-database/releases) keeps each day's, with their checksums.

## Block Tor at your firewall

On Linux, run this once to drop new connections from an `ipset` called `tor`:

```bash
sudo ipset create tor hash:net
sudo iptables -I INPUT -m set --match-set tor src -m conntrack --ctstate NEW -j DROP
```

Then run this once a day to load the latest list. It replaces the old one in a single step, and if the download fails, the old one stays in place:

```bash
curl -fsSL -o tor-ipv4.new https://github.com/internetdata/tor-ip-database/releases/latest/download/tor-ipv4.txt &&
mv tor-ipv4.new tor-ipv4.txt && {
    echo "create tor-new hash:net"
    echo "flush tor-new"
    sed "s/^/add tor-new /" tor-ipv4.txt
    echo "swap tor-new tor"
    echo "destroy tor-new"
} | sudo ipset -exist restore
```

pfSense, OPNsense, FortiGate and most other firewalls can load a list from a URL. These two download without a redirect. Load both if people can reach your site over IPv6, since Tor Browser tries IPv6 first:

```
https://raw.githubusercontent.com/internetdata/tor-ip-database/main/tor-ipv4.txt
https://raw.githubusercontent.com/internetdata/tor-ip-database/main/tor-ipv6.txt
```

If you only want to block the exit nodes, use these instead:

```
https://raw.githubusercontent.com/internetdata/tor-ip-database/main/tor-exit-ipv4.txt
https://raw.githubusercontent.com/internetdata/tor-ip-database/main/tor-exit-ipv6.txt
```

Our [setup guides](https://docs.internetdata.io/integrations/firewalls?utm_source=github&utm_medium=referral&utm_campaign=tor-ip-database) show where each firewall takes it. They're written for the copies on our API, which need a key. These don't.

## Look up an IP address

Plenty of people use Tor just for privacy, so you may not want to block them everywhere. With the MMDB your own code can decide, and ask a Tor visitor for a confirmed email when they sign up. In Python:

```python
# pip install maxminddb
import maxminddb

with maxminddb.open_database("tor_ip_v1.mmdb") as db:
    print(db.get("185.220.101.20"))
```

This prints `{'confidence': 'high', 'last_seen': '2026-12-31'}`. An IP address that isn't in the database gives `None`.

Any MaxMind DB reader can open the file through its generic lookup, and so can our free [`mmdb`](https://github.com/internetdata/mmdb) command line tool: `mmdb read 185.220.101.20 tor_ip_v1.mmdb`.

## What's in the database

| Column | What it says |
| --- | --- |
| `start_ip` | Start IP of the Tor node IP range. |
| `end_ip` | End IP of the Tor node IP range. |
| `confidence` | Confidence of the correctness of this observation. |
| `last_seen` | Last time this observation was made. |

Guard, middle and exit nodes are all in the file, listed the same way. Only exit nodes connect to websites for Tor users, which means a match on your site is nearly always one. A node that leaves Tor is gone from the file within a week.

`tor-exit-ipv4.txt` and `tor-exit-ipv6.txt` have only the exit nodes that worked in the last 24 hours, so they're the shorter lists to load if all you want is to know who comes to your site through Tor.

Tor's bridges aren't in it. They're private entry points that never connect to your site.

The [docs](https://docs.internetdata.io/database/tor-ip?utm_source=github&utm_medium=referral&utm_campaign=tor-ip-database) have the full schema.

## More IP data

- [Relay IP](https://github.com/internetdata/relay-ip-database): the ranges of iCloud Private Relay, Cloudflare WARP and company web gateways, free here too
- [InternetData's API](https://docs.internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=tor-ip-database): look up any IP address without downloading a file
- [All our databases](https://internetdata.io/databases?utm_source=github&utm_medium=referral&utm_campaign=tor-ip-database): geolocation, ASNs, VPNs, companies and more

## License

[CC BY-SA 4.0](LICENSE). Use it for anything you like, commercial work included. Credit InternetData with a link to [internetdata.io](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=tor-ip-database), and if you publish a changed copy of the data, keep it under the same license.

## About InternetData

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=tor-ip-database)

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.
