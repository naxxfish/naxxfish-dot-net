---
title: Set up OpenSSH with post-quantum encryption algorithms
description: Step-by-step guide to setting up post-quantum key exchange (ML-KEM, NTRU Prime) in OpenSSH and PuTTY. Covers both SSH clients and servers on Linux, macOS, and Windows.
author: naxxfish
date: 2026-12-03
type: posts
categories:
- Technology
tags:
- howto
- technology
howto:
  totalTime: PT15M
  supply:
  - OpenSSH 8.5 or above (client and server), or PuTTY 0.83 or above
  steps:
  - name: Update your SSH client
    text: Make sure your SSH client is OpenSSH 8.5 or above, or PuTTY 0.83 or above.
    anchor: configuring-a-openssh-client-to-use-post-quatum-encryption
  - name: Update your SSH server
    text: Make sure your OpenSSH server is version 8.5 or above.
    anchor: configuring-openssh-servers-to-use-post-quantum-encryption
  - name: Configure the client to use post-quantum key exchange
    text: Set the KexAlgorithms directive in ~/.ssh/config (or PuTTY's Kex settings) to prefer or require sntrup761x25519-sha512 and/or mlkem768x25519-sha256.
    anchor: configuring-a-openssh-client-to-use-post-quatum-encryption
  - name: (Optional) Require post-quantum key exchange on the server
    text: Set KexAlgorithms in /etc/ssh/sshd_config.d/ to require post-quantum key exchange algorithms for incoming connections.
    anchor: configuring-openssh-servers-to-use-post-quantum-encryption
---

After the November 2026 [rumours about RSA-2048 being broken](https://piszczek.pl/blog/did-ai-break-rsa-2048?), and the advice from the [US NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) and UK [NCSC](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography) to expedite migration to post-quantum cryptography in the light of recent disclosures (mysterious), you might be asking yourself: how do I migrate to post-quantum encryption with OpenSSH servers?

Fortunately, the OpenSSH project has prepared for this migration years in advance, so it's relatively straightforward. 

## What needs securing

When making a `ssh` connection, the encrypted channel is set up through a **secure key exchange** (kex).  Once this channel is established, all authentication and session data is passed over this channel, and so if that is secure, then so are those parts. 

Since cryptographically relevant quantum computers don't yet exist, these channels are only vulnerable in a "store and decrypt later" attack, where encrypted traffic is stored until a quantum computer is invented (or becomes available to the attacker) in the future.

Using a classical-algorithm-based SSH key for authentication (e.g. RSA) today is fine - as attacking this requires a cryptographically-relevant quantum computer to be available at the time of the attack. When cryptographically relevant quantum computers arrive (known as [Q-Day](https://en.wikipedia.org/wiki/Quantum_threat)), these classical algorithms will be considered broken. Public keys are handed out to any client that connects to a server, and vice versa, and a private key for either can be derived with a quantum computer using a quantum algorithm like [Shor's](https://en.wikipedia.org/wiki/Shor%27s_algorithm). 

There's no need to capture traffic ahead of time to enable this attack.  However, this is attack is only plausible after Q-day, and there's no retro-active risk. At some point before Q-day, you should retire your RSA/ECDSA keys and generate new post-quantum ones when those siganture algorithms become available in OpenSSH.

**What you need to change urgently is the Key Exchange algorithm - once this is secure, even if your encrypted traffic is captured today, it will still be undecryptable after Q-day.**


## Overall steps to start using post-quantum encryption for OpenSSH

* Make sure your SSH client is up to date (OpenSSH 8.5 or above (`ssh -V`), or if you're using PuTTY, version 0.83+ (check the About window))
* Make sure your OpenSSH server is up to date (again, 8.5+)
* Configure your SSH client to use a post-quantum key exchange algorithm
* (optional) configure your SSH servers to prefer (or even require) post-quantum key exchange

### Configuring a OpenSSH Client to use post-quatum encryption

This depends on what SSH client you like to use. 

#### PuTTY

Head to the [PuTTY download page](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and get the latest copy. 

When you start PuTTY, go to the `Connection -> SSH -> Kex` settings. Adjust the **algorithm selection policy**, select `NTRU Prime / Curve25519 hybrid kex` and click up until it's at the top of the list. Do the same with `ML-KEM / Curve25519 hybrid kex`. 

If you wish, for each other algorithm move them Down until the `-- Warn below here --` marker, so you know when a non-quantum secure key exchange is being used. 


#### OpenSSH 

OpenSSH supports two post-quantum key exchange algorithms.  They were introduced over time and are available in different versions:

* `sntrup761x25519-sha512` **(NTRU Prime)** - in versions 8.5 and above
* `mlkem768x25519-sha256` **(ML-KEM)** - in versions 9.9 and above

To configure which key exchange algorithms to use when connecting, edit your `~/.ssh/config` or system wide in `/etc/ssh/ssh_config`, adding a [`KexAlgorithms` directive](https://man.openbsd.org/ssh_config#KexAlgorithms). 


Use the following config for OpenSSH 9.9+:
```
KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256
```

Use this config for OpenSSH 8.5 to 9.8:
```
KexAlgorithms ^sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256
```

These configs will *prefer* post-quantum safe algorithms, but not *require* it. 

To *require* the use of post-quantum safe algorithms, omit the `^` from the start of the list and remove `diffie-hellman-group-exchange-sha256`. 

```
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com
```


If a specific host that you need to connect to does not support a post-quantum key exchange, but you don't want to support classical algorithms by default, you may override that particular host (or group of hosts) with a `Host` keyword, retaining post-quantum as default using `Host *` at the end of the configuration file:

```
Host oldster.example.com
    KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256

Host *.oldservers.example.com
    KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,diffie-hellman-group-exchange-sha256

Host *
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com
```

##### macOS

If you're on macOS Sonoma up to Sequoia, you should have OpenSSH 9.x as part of the system, which only supports `sntrup761x25519-sha512`. As of the Tahoe you should have OpenSSH 10+ and have support for `mlkem768x25519-sha256` as well. 

##### Linux

To use post-quatum encryption on Linux, make sure you are running an OpenSSH 8.5+, then configure it to use and prefer post quantum key exchange algorithms with the configuration above, depending on what version you have.

Run `ssh -V` to check which version is currently installed on your system to ensure it is 8.5+. What versions are available will depend on your distro.

Ubuntu versions before 20.04 do not have post-quantum key exchange support in their version of OpenSSH. Ubuntu 22.04 (jammy) comes with [OpenSSH 8.9](https://packages.ubuntu.com/jammy/openssh-client), Ubuntu 24.04 (noble) comes with [OpenSSH 9.6](https://packages.ubuntu.com/search?suite=noble&searchon=names&keywords=openssh), Ubuntu 26.04 (resolute) comes with [10.x](https://packages.ubuntu.com/resolute/openssh-client). 

It goes without saying, Arch Linux is on the latest version of OpenSSH (10.6 as of writing). 

Apply the ssh configuration as above. 

### Configuring OpenSSH Servers to use post-quantum encryption

To set up post quantum encryption on a server, first make sure you have updated the server to OpenSSH 8.5+ (earlier versions do not have any post-quantum key exchange algorithms). 

If you want to require users connect to your servers with post-quantum key exchanges, you can add a config to `/etc/ssh/sshd_config` or, if your system includes a `Include /etc/ssh/sshd_config.d/*.conf` line, create a new file in `/etc/ssh/sshd_config.d/` to require the use of these algorithms using the [`KexAlgorithms` directive](https://man.openbsd.org/sshd_config#KexAlgorithms). If you do this, make sure your client supports the algorithms first, or you'll get locked out!

To require post-quantum key exchange on the server, create the file `/etc/ssh/sshd_config.d/99-pq-key-ex.conf` and add this to it:

```
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com
```

This specifies that only these two algorithms may be used. 

Test the new config by running a sshd config test:
```
sudo sshd -t
```

If you get an error like:
```
Bad SSH2 KexAlgorithms 'mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com'.
```

You're running a version prior to OpenSSH 9.9. Remove `mlkem768x25519-sha256` from the start and try again.  


Once the config test passes, reload the service, e.g. if you're using systemd and the service is called `sshd`:

```
sudo systemctl reload sshd
```

### Verify that a ssh connection is using post-quantum key exchange

You can verify that you're using post-quantum key exchanges, try connecting to a host and look for the relevant line in the output which specifies which key exchange algorithm is being used.

```sh
$ ssh -v -N <hostname> 2>&1 | grep -e "kex: algorithm: "
debug1: kex: algorithm: sntrup761x25519-sha512@openssh.com
<Ctrl-C>
```

In the output above, we can see we are using NTRU Prime, which is one of the post-quantum algorithms. 

## Conclusion

Migrating to post-quantum encryption is not that scary for OpenSSH server administrators, providing your distro has an up-to-date OpenSSH package. Why not get started on this today? 

## References
 * [Google Cloud - Best Practices for using post-quantum SSH](https://docs.cloud.google.com/compute/docs/connect/ssh-best-practices/post-quantum-ssh#putty-app)
 * [OpenSSH Manual pages](https://www.openssh.org/manual.html)
 * [OpenSSH Post-Quantum Cryptography](https://www.openssh.org/pq.html)
