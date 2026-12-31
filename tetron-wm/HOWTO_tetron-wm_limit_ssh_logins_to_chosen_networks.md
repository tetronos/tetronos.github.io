# How to limit ssh logins to chosen networks

By default anyone who has a key or a password can log in to a machine over ssh, from everywhere. **Settings > SSH Access** changes that: only the networks you tick may log in, for example your tetron mesh, your home network and Tailscale. The ssh server refuses everybody else before the login.

It needs Linux with systemd, the OpenSSH server and `sudo`.

## Turn it on

1. Attach to the desktop the way you normally do, over ssh or at the machine.
2. Open **Settings** (`Ctrl+Space`, then `,`) and go to **SSH Access**.
3. Change **Who may log in over ssh** to *only these networks*. tetron, the LAN and Tailscale are ticked if the machine has them.
4. Tick or untick networks. **Add IP range** takes an address or a range such as `192.168.1.0/24`.
5. Press Enter on **Apply**. A window opens, asks for your `sudo` password and makes the change.
6. **Within 10 minutes**, open a second ssh connection to the machine and run `tetron-wm attach -c` there. Settings now shows that a new login works. Press **Keep**.

Leave the first terminal open until you have pressed Keep.

If you do nothing, the machine goes back to what it was after 10 minutes, or at a reboot. That is on purpose: when the new list locks you out, you only have to wait. **Revert now** goes back at once.

Apply refuses a list that does not contain the address you are connected from.

## The networks

| Row | What it is |
| --- | --- |
| tetron mesh | all tetron networks this machine has joined |
| LAN | the network of the default route |
| Tailscale | all Tailscale addresses |
| ZeroTier, VPN | other private networks |
| VM network, Docker, Bridge | virtual machines and containers on this machine, one row for each |
| an IP range | typed by you |

The list saves addresses, not names. When you join another wifi, it is not allowed just because it is your LAN now: the row says that it has other addresses, and Enter takes them over.

The machine's own console always works and needs no row.

## From a shell

| Command | What it does |
| --- | --- |
| `tetron-wm ssh-access status` | the list, whether this login is in it, and the networks of this machine |
| `tetron-wm ssh-access keep` | keep a change; run it in a new ssh login or at the machine |
| `tetron-wm ssh-access revert` | go back to what was before the change, now |
| `tetron-wm ssh-access off` | let everybody log in again |
| `tetron-wm ssh-access script` | print the script that runs as root |

## Good to know

- **It counts for every use of ssh** on this machine: also `scp`, `sftp`, `git` and `rsync`.
- **Connections that are open stay open.** The list counts for new logins. Remove somebody who watches your desktop in the `WATCHING` menu (leader `u`).
- **Tick more than one way in.** If only tetron and Tailscale are ticked and both are down, nobody can log in over ssh, and you need the machine's own console.
- **The same addresses elsewhere.** Many home networks use `192.168.1.0/24`. On a laptop that travels, untick LAN.
- **A rented server** has the provider's private network as its LAN. Untick it unless you trust it.
- **Any ssh port.** The list counts on every port the ssh server listens on.
- **Port forwarding on a router** works when the router passes on the real address of the other side. If it puts its own address there, everybody from outside looks like your LAN and gets in when LAN is ticked. `echo $SSH_CONNECTION` in such a login shows the address that counts, first in the line.
- **A second ssh server** on this machine, such as Dropbear, does not read this rule.
- **Jump hosts.** The address that counts is that of the last machine before this one.
- **Tailscale SSH** answers logins itself and does not ask the ssh server, so this list does not count for it ([Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh)).
- **It does not replace ssh keys.** Everybody in the ticked networks can still try to log in.

## Add a firewall

This setting refuses the login, but others can still reach the ssh server. A firewall drops them earlier, which also helps if the ssh server itself has a security hole, and keeps failed logins out of the log. tetron-wm never changes firewall rules; add them yourself if you want them.

Take the ranges from `tetron-wm ssh-access status`, and your ssh port if it is not 22. **First allow, then block**, keep a second ssh connection open while you do it, and allow the other services of the machine too, because these firewalls block everything that is not allowed.

With [ufw](https://manpages.ubuntu.com/manpages/noble/en/man8/ufw.8.html) (Ubuntu, Debian):

```sh
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw allow from 100.64.0.0/10 to any port 22 proto tcp
sudo ufw status numbered      # delete a rule that allows ssh from anywhere: sudo ufw delete NUMBER
sudo ufw enable
```

With [firewalld](https://firewalld.org/documentation/man-pages/firewall-cmd.html) (Fedora):

```sh
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="22" protocol="tcp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="100.64.0.0/10" port port="22" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --reload
```

When you change the ssh port or the ticked networks, change these rules too. On a tetron machine, leave UDP port 43737 open for the mesh. **tui-firewall** in the Store shows and changes the rules of both in the terminal.

## What it writes

- `/etc/tetron-wm/ssh-access.toml`: the list.
- `/etc/ssh/sshd_config.d/10-tetron-wm-ssh-access.conf`: the rule for the ssh server ([sshd_config, Match](https://man.openbsd.org/sshd_config#Match)). Your `sshd_config` is not changed.
- `/var/lib/tetron-wm/ssh-access/`: the state before a change, and a copy of the script.

`apt remove tetron-wm` keeps the rule, so that ssh does not open to everybody by surprise. `apt purge tetron-wm` removes it. If you installed tetron-wm without apt, run `tetron-wm ssh-access off` before you delete it.
