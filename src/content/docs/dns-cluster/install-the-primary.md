---
title: Install the primary
description: "Where to put a DNS cluster's primary and which name to give it, installing it on an Elpan server or on a machine of its own, the settings to check before anything joins, the ports to open, and the first administrator."
sidebar:
  order: 1
---

The primary holds the zones and takes the changes. It needs a name that
stays the same, since every server and secondary that joins keeps it.

## Choose the machine and its name

An Elpan server can be the primary, for itself and for others. A machine of
its own keeps the cluster apart from the fate of one server, and is better
once several servers depend on it. It needs Enterprise Linux 10, a public
address and a hostname of its own, such as `dns0.example.net`, that already
resolves to it.

Give it an IPv6 address if any secondary will have one. The primary asks each
secondary on every address it has, to see that it answers, and without IPv6
of its own it can't [check those](add-a-secondary.md#not-checked-from-here).

:::caution[Not a name the cluster itself serves]
Should the primary have to move to another address, its name has to follow,
and that change can't be made in a zone that waits for the primary. Give a
primary on a machine of its own a name in a zone you keep elsewhere.
:::

## On an Elpan server

```
dnf install elpan-dns-cluster-primary
```

It starts by itself. The server's web server serves it at
`https://<server hostname>/elpan-dns-cluster/`, with the certificate it has,
and the server's firewall opens the one extra port, UDP 51830. If the
provider has a firewall in front of the server, open that port there too.

## On a machine of its own

The packages are in a public repository, which needs no license:

```
dnf config-manager --add-repo https://repo.elpan.io/dns-cluster/elpan-dns-cluster.repo
dnf install elpan-dns-cluster-primary
```

dnf asks whether to trust the two keys that the packages are signed with, each
one twice. Say yes when the fingerprint is the one here:

| `From` ends with | Fingerprint |
| --- | --- |
| `RPM-GPG-KEY-elpan` | `6703 BB18 64E1 0EE2 F4C4 F75C EFC0 2436 EE54 28A6 4618 CFDA 0C7E 31AA 09AC 71D1` |
| `RPM-GPG-KEY-elpan-v4` | `E466 4FCB 8731 E53B 6939 0B8C 8606 6009 3442 D9C4` |

On a new machine it may ask about the keys of the operating system as well.

This brings a small web server too, which gets a certificate from Let's
Encrypt for the primary's name.

Open these ports, at the provider as well:

| Port | From | For |
| --- | --- | --- |
| 443 TCP | the member servers, the secondaries, your browser | Changes, joining and the web page |
| 51830 UDP | the secondaries | The encrypted tunnel their copy comes through |
| 80 TCP | everywhere | Getting the certificate |

With firewalld:

```
firewall-cmd --permanent --add-service=http --add-service=https \
    --add-port=51830/udp && firewall-cmd --reload
```

Nothing asks the primary on port 53, so leave it closed unless the machine is
also a secondary.

## Check its settings

The first start writes `/etc/elpan/dns-cluster/primary.env` for the hostname
the machine had at that moment:

```
PUBLIC_URL=https://dns0.example.net/elpan-dns-cluster/
ENDPOINT=dns0.example.net:51830
```

If the name is wrong, correct both lines before anything joins, and restart:

```
systemctl restart elpan-dns-cluster-primary-pod.service
```

`PUBLIC_URL` must keep the path `/elpan-dns-cluster/`, with the slash at its
end. Changing it later means joining every server and secondary again.

## The first administrator

The first start takes a minute or so. This is silent once the primary is
ready:

```
podman exec elpan-dns-cluster-primary-gateway /elpan-dnsc-gateway health
```

Then make the first administrator, which prints a password:

```
elpan-dnsc admin create <name>
```

Sign in at `PUBLIC_URL`, and change the password and turn on two-factor
authentication under **Your account**. These administrators are the
cluster's own: an admin user of an Elpan server isn't one of them.

Give each person a name of their own with the same command, so the web page's
**Audit log** says who did what. On the primary you also help one who can't
sign in, and take access away:

```
elpan-dnsc admin list
elpan-dnsc admin password <name>      # prints a new password
elpan-dnsc admin reset-totp <name>    # for a lost phone
elpan-dnsc admin remove <name>
```

If the page doesn't open on a machine of its own, the certificate is the
usual cause: the name doesn't resolve to the machine yet, or port 80 is
closed. The log says which:

```
journalctl -u elpan-dns-cluster-tls.service
```

Next, [add the secondaries](add-a-secondary.md).
