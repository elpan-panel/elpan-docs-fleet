---
title: Checks from outside
description: "What the observability server checks on every server from the internet: ports, certificates, hosted sites and blocklists, the two registrations blocklists need, and satellites that check from your customers' own networks."
sidebar:
  order: 4
---

Every minute the observability server connects to each server as a stranger
would: to the panel, the mail ports, the DNS, SSH, and with a ping. It needs
only the entry in `fleet.yaml`, not a credential.

A port a server doesn't serve on purpose fails its check. Leave it out in the
server's entry, and run `./obsctl render`:

```yaml
  skip: [pop3s, managesieve]
```

## Hosted sites

`sites` adds websites. A bare address passes on any answer, also a 404, so it
says that the web server is up. To know that the site works, say what a good
answer is:

```yaml
  sites:
    - https://www.kerinci-data.test/
    - url: https://api.kerinci-data.test/health
      status: [200]
      body: '"status":\s*"ok"'
```

The certificates of all these are watched too. An alert comes 14 days before
one expires, and a page 3 days before.

## Blocklists

Every 30 minutes, each server's addresses and mail names are looked up in the
major blocklists. When one is listed, its mail starts to be refused, and
customers notice before you do.

The lists refuse questions that come through a shared resolver, so the
observability server has a resolver of its own. Two of them want something from
you once:

- **Barracuda** answers only addresses that are registered with it. Register
  the observability server's at barracudacentral.org; it is free.
- **Spamhaus** lets you use its public servers for small, non-commercial use.
  A hosting company usually needs a key of its Data Query Service. Set it as
  `SPAMHAUS_DQS_KEY` in `.env`, then run `./obsctl up`.

The *DNSBL* dashboard shows the listings, and whether each list still answers.

## From your customers' networks

The observability server sees your servers from one data centre. A customer at
home may see something else: an ISP with a broken route, or one that blocks an
address. A *satellite* is a small program on a machine in such a network. It
checks every server from there and reports back.

**1. On a Linux machine** in that network, such as a small computer at a
colleague's home:

```bash
docker run -d --name elpan-satellite --restart always --network host \
  -v elpan-satellite:/var/lib/elpan-satellite \
  -e ELPAN_SATELLITE_ENDPOINT=https://obs.kerinci-data.test \
  ghcr.io/elpan-panel/elpan-satellite:latest
docker exec elpan-satellite elpan-satellite id
```

The second command shows its pairing code. Keep the volume: it is the
satellite's identity.

**2. On the observability server**, get the database that tells which ISP an
address belongs to, then find the satellite and approve it by that code:

```bash
./obsctl geoip
./obsctl satellite pending
./obsctl satellite approve ABCD-EFGH --id sin-home-01 --site "Singapore"
```

Run `./obsctl geoip` again every month.

The *Reachability* dashboard then has a row for each server and a column for
each ISP. One satellite can't tell a problem of its ISP from one of its own
line, so have more than one, with different ISPs.

There are also a Raspberry Pi image and an Android app, and ways to run it on a
NAS or with systemd:
[elpan-observability-satellite](https://github.com/elpan-panel/elpan-observability-satellite)
has the instructions for each.
