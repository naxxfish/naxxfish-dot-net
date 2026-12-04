---
title: Set up OpenSSH with post-quantum encryption algorithms
author: naxxfish
date: 2026-12-03
type: posts
categories:
- Technology
---

After the November 2026 [rumours about RSA-2048 being broken](https://piszczek.pl/blog/did-ai-break-rsa-2048?), and the advice from the [US NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) and UK [NCSA](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography) to expedite migration to post-quantum cryptography in the light of recent disclosures (mysterious), you might be asking yourself:

> How do I migrate to post-quantum encryption with OpenSSH servers?

Fortunately, the OpenSSH project has prepared for this migration years in advance, so it's relatively straightforward. 

## What needs securing

When making a `ssh` connection, the encrypted channel is set up through a process of a secure key exchange.  Once this channel is established, all authentication and session data is passed over this channel, and so if that is secure, then so are those parts. 

Since cryptographically relevant quantum computers don't yet exist, these connections are only vulnerable in a "store and decrypt later" attack, where encrypted traffic is stored until a quantum computer is invented (or becomes available to the attacker) in the future. 

In that case, if a classical encryption was used for the channel, an attacker would be able to decrypt this, capture the authentication exchange and decrypt _that_ as well - and from that point onwards they may be able to log into your server. However, that won't be a problem until the day that quantum computer exists. 

The upshot of this is that, using a classical algorithm based SSH key (e.g. RSA) today is fine, but this will need to be changed once cryptographically-relevant quantum computers are available ("Q-day"). 

**What needs to change ASAP is the Key Exchange process - once this is secure, even if your encrypted traffic is captured today, it will still be unencryptable after Q-day.**

Authentication (which rely on the signature algorithms) is less of a concern today - since providing the encrypted traffic captured today is post-quantum, even though the current algorithms used for signatures are classical and vulnerable, they can be exchanged over a post-quantum tunnel. OpenSSH does not yet support post-quantum signature algorithms - when it does, you should retire your old RSA / ECDSA keys and generate new ones using their implemented post-quantum signature algorithms. 

## Steps Required

* Make sure your SSH client is up to date (OpenSSH 9.0 or above (`ssh -V`), or if you're using PuTTY, version 0.83+ (check the About window))
* Make sure your OpenSSH server is up to date (again, 9.0+)
* Configure your SSH client to use a post-quantum key exchange algorithm
* (optional) configure your SSH servers to prefer (or even require) post-quantum key exchange


### Updating and configuring your OpenSSH Client

This depends on what SSH client you like to use. 

#### PuTTY

Head to [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) - head to the download page and get the latest copy. 

When you start PuTTY, go to the `Connection -> SSH -> Kex` settings. Adjust the **algorithm selection policy**, select `NTRU Prime / Curve25519 hybrid kex` and click up until it's at the top of the list. Do the same with `ML-KEM / Curve25519 hybrid kex`. 

If you wish, for each other algorithm move therm Down until the `-- Warn below here --` marker, so you know when a non-quantum secure key exchange is being used. If you want to prevent the use of classical algorithms, you can move them below the `-- Do not use below here --` marker. 


#### OpenSSH 

OpenSSH supports two post-quantum key exchange algorithms.  They were introduced over time and are available in different versions:

* `sntrup761x25519-sha512` - in versions 9.0 and above
* `mlkem768x25519-sha256` - in versions 10.0 and above

To configure which key exchange algorithms to use when connecting, edit your `~/.ssh/ssh_config` or system wide in `/etc/ssh/ssh_config`, adding a [`KexAlgorithms` directive](https://man.openbsd.org/ssh_config#KexAlgorithms). 


For OpenSSH 10.0 and above:
```
KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256
```

For OpenSSH 9.0 to 10.0:
```
KexAlgorithms ^sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256
```

These configs will *prefer* post-quantum safe algorithms, but not *require* it. 

To *require* thew use of post-quantum safe algorithms, omit the `^` from the start of the list and remove `diffie-hellman-group-exchange-sha256`. 

```
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com
```


If a specific host that you need to connect to does not support a post-quantum key exchange, but you don't want to generally support classical algorithms by default, you may override that particular host (or group of hosts) with a `Host` keyword:

```
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com

Host oldster.example.com
    KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256

Host *.oldservers.example.com
    KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256

```

##### macOS

If you're on macOS Sonoma up to Sequoia, you should have OpenSSH 9.x as part of the system, which only supports `ntrup761x25519-sha512`. As of the later Sequoia you should have OpenSSH 10+ and have support for `mlkem768x25519-sha256` as well. 

##### Linux

What version you have available to you will entirely depend on your distro. Check to see what version your distro version comes packaged with, use `ssh -V`. 

Ubuntu 24.04 (noble) comes with [OpenSSH 9.x](https://packages.ubuntu.com/search?suite=noble&searchon=names&keywords=openssh), Ubuntu 26.04 (resolute) comes with [10.x](https://packages.ubuntu.com/resolute/openssh-client). Ubuntu versions before 24.04 do not have post-quantum key exchange support. 

It goes without saying Arch Linux is on the latest version of OpenSSH (10.6 as of writing). 

### (optional) Configuring your OpenSSH Servers

Make sure you have updated the server to OpenSSH 9.0+ (earlier versions do not have any post-quauntum key exchange algorithms). 

If you want to require users connect to your serers with post-quantum key exchanges, you can add a config to `/etc/ssh/sshd_config.d/` to require the use of these algorithms using the [`KexAlgorithms` directive](https://man.openbsd.org/sshd_config#KexAlgorithms). If you do this, make sure your client supports the algorithms first , or you'll get locked out!

To require post-quantum key exchange on the server, create the file `/etc/ssh/sshd_config.d/99-pq-key-ex.conf` and add this to it:

```
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com
```

This specifies that only these two algorithms may be used. 

Test the new config by running a sshd config test:
```
sudo sshd -t
```

If you can an error like:
```
Bad SSH2 KexAlgorithms 'mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com'.
```

You're running a version prior to OpenSSH 9.9. Remove `mlkem768x25519-sha256` from the start and try again.  


Once the config test passes, reload the service, e.g. if you're using systemd and the service is called `sshd`:

```
sudo systemctl reload sshd
```


## Conclusion

Migrating to post-quantum encryption is not that scary for OpenSSH server administrators, providing your distro has an up to date OpenSSH package. Why not get started on this today? 

## References
 * [Google Cloud - Best Practices for using post-quantum SSH](https://docs.cloud.google.com/compute/docs/connect/ssh-best-practices/post-quantum-ssh#putty-app)
 * [OpenSSH Manual pages](https://www.openssh.org/manual.html)
 * [OpenSSH Post-Quauntum Cryptography](https://www.openssh.org/pq.html)
