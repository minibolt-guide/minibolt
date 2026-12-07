---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
---

# SatoshiTop

[SatoshiTop](https://github.com/st3b1t/SatoshiTop) (`satop`) is a terminal dashboard to monitor a Bitcoin full node, "an htop for Bitcoin". On one screen it shows the system (CPU, RAM, disks, network, temperature, processes) and the node (sync, fees, mempool, last blocks, peers), reading Bitcoin Core through its RPC interface. It runs over SSH or directly on the node's screen.

{% hint style="success" %}
Difficulty: Easy
{% endhint %}

<figure><img src="https://github.com/st3b1t/SatoshiTop/blob/master/docs/images/satoshitop-v3.0.4.png?raw=true" alt=""><figcaption></figcaption></figure>

## Requirements

* [Bitcoin Core](../../bitcoin/bitcoin/bitcoin-core.md)
* [Rustup + Cargo](rustup-cargo.md), with Rust 1.88 or later

## Preparations

SatoshiTop only reads the node through RPC on `127.0.0.1:8332`: it does not open any port, so no firewall rule is needed.

It authenticates with the `.cookie` file of Bitcoin Core. If you followed the [Bitcoin Core](../../bitcoin/bitcoin/bitcoin-core.md) guide, the cookie is readable by the "bitcoin" group (`rpccookieperms=group`) and the `admin` user is already a member of it.

* With user `admin`, check that you can read the cookie:

```sh
ls -l /data/bitcoin/.cookie
```

**Example** of expected output:

```
-rw-r----- 1 bitcoin bitcoin 75 Dec  7 10:12 /data/bitcoin/.cookie
```

## Installation

### Compile from source

* With user `admin`, install the build dependencies:

```sh
sudo apt update && sudo apt install build-essential git
```

* Go to the temporary folder:

```sh
cd /tmp
```

* Set a temporary version environment variable for the installation:

```sh
VERSION=3.0.5
```

* Clone the source code from GitHub and enter the folder:

{% code overflow="wrap" %}
```sh
git clone --branch v$VERSION https://github.com/st3b1t/SatoshiTop.git && cd SatoshiTop
```
{% endcode %}

* Compile it. This can take a few minutes:

```sh
cargo build --release --locked
```

**Example** of expected output:

```
[...]
   Compiling satoshitop v3.0.5 (/tmp/SatoshiTop)
    Finished `release` profile [optimized] target(s) in 3m 12s
```

* Install the binary:

```sh
sudo install -m 0755 -o root -g root -t /usr/local/bin target/release/satop
```

* Check the installed version:

```sh
satop --version
```

**Example** of expected output:

```
SatoshiTop v3.0.5 (2181858) - by st3b1t
Bitcoin full node monitoring dashboard for terminal
https://github.com/st3b1t/SatoshiTop
```

* Go back to the home folder and delete the source code:

```sh
cd && rm -rf /tmp/SatoshiTop
```

{% hint style="info" %}
Precompiled binaries for x86\_64 and aarch64 are also available on the [releases page](https://github.com/st3b1t/SatoshiTop/releases) of the project.
{% endhint %}

## Configuration

* With user `admin`, create the configuration file `~/.satoprc`. It is a commented example with every option, written with permissions `0600`:

```sh
satop --confgen
```

* Edit it:

```sh
nano ~/.satoprc
```

* Uncomment the `rpccookiefile` line and set it to the Bitcoin Core cookie. Save and exit:

```ini
rpccookiefile=/data/bitcoin/.cookie
```

## Run

* With user `admin`, start the dashboard:

```sh
satop
```

* To show the dashboard on the screen attached to the node, from your SSH session, give the console device. `satop` takes its size and draws there:

```sh
satop --tty /dev/tty1
```

{% hint style="info" %}
For the permissions on the console device and small displays, see [Showing satop on the machine's console](https://github.com/st3b1t/SatoshiTop/blob/master/docs/console.md).
{% endhint %}

* To start with a single panel filling the screen, such as the mempool on a small display, give its name:

```sh
satop --show mempool
```

### Bash completion

* With user `admin`, install the completion of the options for your user:

```sh
mkdir -p ~/.local/share/bash-completion/completions
satop --completion > ~/.local/share/bash-completion/completions/satop
```

It takes effect in new sessions or after running:

```sh
source ~/.local/share/bash-completion/completions/satop
```


## Extras (only for fullnode having a Display)

### Show at boot as SystemD daemon

SatoshiTop can take the place of the login prompt on the first console `tty1`, the one shown by a screen connected to the node.

* With user `admin`, create the systemd service:

```sh
sudo nano /etc/systemd/system/satop.service
```

{% hint style="info" %}
This configuration is the unit `scripts/satop.service` of the cloned repository ([on GitHub](https://github.com/st3b1t/SatoshiTop/blob/master/scripts/satop.service)), with `User=admin`. Its comments explain the other options, such as a configuration file for the whole machine. If you still have the source code in `/tmp/SatoshiTop`, you can copy it instead and change `User=bitcoin` to `User=admin`: `sudo install -m 0644 /tmp/SatoshiTop/scripts/satop.service /etc/systemd/system/satop.service`
{% endhint %}

* Paste the following configuration. Save and exit:

```
# MiniBolt: systemd unit for SatoshiTop
# /etc/systemd/system/satop.service

[Unit]
Description=SatoshiTop dashboard on the console
After=network-online.target bitcoind.service
Wants=network-online.target
Conflicts=getty@tty1.service
After=getty@tty1.service

[Service]
User=admin
Environment=TERM=linux
ExecStart=/usr/local/bin/satop
StandardInput=tty
StandardOutput=tty
TTYPath=/dev/tty1
TTYReset=yes
TTYVHangup=yes
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

* Reload systemd, then enable and start the service:

```sh
sudo systemctl daemon-reload && sudo systemctl enable --now satop
```

{% hint style="info" %}
With `Restart=always` the dashboard comes back five seconds after `q`. To stop it and get the login prompt back: `sudo systemctl stop satop && sudo systemctl start getty@tty1`
{% endhint %}

## Upgrade

* Follow the [Compile from source](satoshitop.md#compile-from-source) section again, replacing the environment variable `VERSION=x.x.x` value with the latest one.

* If you installed the [service](satoshitop.md#show-on-the-nodes-screen-at-boot), restart it:

```sh
sudo systemctl restart satop
```

## Uninstall

{% hint style="danger" %}
Warning: This section removes the installation. Run these commands only if you intend to uninstall.
{% endhint %}

### Uninstall service

* If you installed it, stop the service, disable it and delete it:

```sh
sudo systemctl disable --now satop
```

```sh
sudo rm /etc/systemd/system/satop.service && sudo systemctl daemon-reload
```

### Uninstall binary and configuration

* With user `admin`, delete the binary, the configuration file and the bash completion:

```sh
sudo rm /usr/local/bin/satop
```

```sh
rm -f ~/.satoprc ~/.local/share/bash-completion/completions/satop
```
