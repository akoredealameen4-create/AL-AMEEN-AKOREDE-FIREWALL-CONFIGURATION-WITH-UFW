# AL-AMEEN-AKOREDE-FIREWALL-CONFIGURATION-WITH-UFW
## Project Overview

This project demonstrates the configuration and verification of a basic firewall on a Linux system using UFW, which stands for **Uncomplicated Firewall**.

The firewall was installed and enabled on Kali Linux. Rules were added to allow SSH, HTTP, and HTTPS traffic, deny incoming MySQL traffic, block all incoming traffic from a selected source address, and block SSH traffic from another selected source address.

The final status output confirms that UFW is active. It also shows that incoming traffic is denied by default, outgoing traffic is allowed by default, and firewall logging is enabled at the low level.

HTTP traffic on port 80 is intentionally allowed by me in this configuration, so it isn't a mistake.

## What Is a Firewall?

A firewall controls network traffic entering or leaving a computer or network. It evaluates connections against a set of rules and allows or blocks them according to details such as the source address, destination address, port, protocol, and direction of the traffic.

A host based firewall runs on an individual computer. It can help protect that computer by limiting which network services other devices can reach. For example, a firewall can allow remote administration while blocking access to a database service from other systems.

A firewall is one part of a system’s security. It does not replace secure application configuration, strong passwords, software updates, or monitoring. A firewall rule can reduce exposure, but it cannot make an insecure application safe by itself.

## What Is UFW?

UFW is a command line tool for managing firewall rules on Linux systems. It provides readable commands for common tasks such as allowing a service, denying a port, and blocking traffic from a particular address.

UFW applies rules through the Linux firewall system. It can manage incoming traffic, outgoing traffic, and routed traffic. Its status commands display whether the firewall is active and which rules are currently configured.

## Why Network Firewall Configuration Matters

A computer may run services that need to communicate over a network. If every service accepts connections from every other device, the system may expose more functionality than necessary.

Firewall rules help reduce that exposure. Administrators can allow traffic that supports the system’s purpose and deny traffic that is unnecessary or should be limited. For example, a web server may need to accept HTTP and HTTPS connections, while a database server may only need to accept database connections from a specific application host.

Reviewing the firewall also helps confirm that the rules match the intended design. The final UFW status should be checked after rules are changed, because the active rule list is the best record of what the firewall is currently enforcing.

## Authorization and Responsible Use

Firewall rules affect which systems can communicate with a computer. Configure them only on systems you own or are authorized to administer.

Before changing firewall rules on a remote system, confirm that the rules will not block the connection you need for administration. Keep a recovery method available when changing remote access rules. Review the effect of each rule before applying it, especially when blocking all traffic from a source address.

## System and Scan Information

| Item | Details |
|---|---|
| Operating system | Kali Linux |
| Firewall tool | UFW |
| UFW package version | `0.36.2-10` |
| Firewall status | Active |
| Default incoming policy | Deny |
| Default outgoing policy | Allow |
| Routed traffic policy | Disabled |
| Logging | Enabled at low level |

## Installing UFW

UFW was installed using:

```bash
sudo apt install ufw
```

The package manager reported that UFW version `0.36.2-10` was installed successfully. It also created UFW’s default configuration files and enabled the UFW service to start with the system.

On a Debian based Linux system, package information can first be refreshed with:

```bash
sudo apt update
```

Then UFW can be installed with:

```bash
sudo apt install ufw
```

## Enabling UFW

The firewall was enabled with:

```bash
sudo ufw enable
```

The terminal confirmed:

```text
Firewall is active and enabled on system startup
```

This indicates that UFW was active and set to start automatically with the system.

When enabling a firewall on a system accessed over SSH, make sure the SSH rule is in place before enabling the firewall. Otherwise, the firewall could interrupt remote administration.

## Configured Rules

The rules below are based on the final `sudo ufw status numbered` output supplied for this project.

| Rule | Action | Source | Purpose |
|---|---|---|---|
| `22/tcp` | Allow | Anywhere | Permit SSH administration |
| `80/tcp` | Allow | Anywhere | Permit HTTP web traffic |
| `443` | Allow | Anywhere | Permit HTTPS web traffic |
| `3306/tcp` | Deny | Anywhere | Block incoming MySQL connections |
| Anywhere | Deny | `192.168.1.100` | Block all incoming traffic from the selected address |
| `22/tcp` | Deny | `203.0.113.0` | Block SSH from the selected address |
| `22/tcp` IPv6 | Allow | Anywhere | Permit SSH over IPv6 |
| `80/tcp` IPv6 | Allow | Anywhere | Permit HTTP over IPv6 |
| `443` IPv6 | Allow | Anywhere | Permit HTTPS over IPv6 |
| `3306/tcp` IPv6 | Deny | Anywhere | Block incoming MySQL connections over IPv6 |

The source address rules shown in the supplied output are IPv4 rules. The standard service rules for SSH, HTTP, HTTPS, and MySQL appear for both IPv4 and IPv6.

## What Each Rule Achieves

### Allow SSH on port 22

The final status shows SSH allowed on port `22/tcp` from anywhere for IPv4 and IPv6.

SSH provides encrypted remote command line access to a Linux system. This rule allows an administrator to connect remotely when SSH is installed and running.

SSH is a management service, so it should only be available to trusted users and networks where possible. The separate SSH deny rule further restricts access from the source address `203.0.113.0`.

The SSH rule was added with:

```bash
sudo ufw allow ssh
```

The equivalent port based command was also entered:

```bash
sudo ufw allow 22/tcp
```

UFW reported that the rule already existed, so it did not add a duplicate rule.

### Allow HTTP on port 80

The final status shows HTTP allowed on port `80/tcp` from anywhere for IPv4 and IPv6.

HTTP is commonly used by web servers to deliver websites and other web content. This rule allows clients to connect to an HTTP service running on the system.

HTTP was intentionally allowed for this task. The rule was added with:

```bash
sudo ufw allow 80/tcp
```

The final status output shows that this is the active rule. An earlier deny rule for HTTP was replaced by the allow rule.

### Allow HTTPS on port 443

The final status shows port `443` allowed from anywhere for IPv4 and IPv6.

HTTPS is commonly used for encrypted communication between web clients and web servers. Allowing this port permits clients to connect to an HTTPS service if one is running on the system.

The rule was added with:

```bash
sudo ufw allow https
```

### Deny MySQL on port 3306

The final status shows incoming traffic to `3306/tcp` denied from anywhere for IPv4 and IPv6.

MySQL commonly uses port 3306 for database connections. Blocking incoming connections to this port reduces the chance that clients can connect directly to the database from arbitrary network locations.

The rule was added with:

```bash
sudo ufw deny 3306/tcp
```

If a system requires remote database access, it is safer to allow connections only from the specific application server or trusted network that needs access. The supplied rule denies access from all sources.

### Deny all incoming traffic from 192.168.1.100

The final status shows all incoming traffic denied from `192.168.1.100`.

This rule blocks the selected source address from reaching incoming services on the Linux system. It demonstrates how a firewall can block a particular host rather than only blocking one service.

The rule was added with:

```bash
sudo ufw deny from 192.168.1.100
```

The effect of this rule depends on whether `192.168.1.100` is the actual source address seen by the Linux system. Network address translation or routing may cause the system to see a different source address.

### Deny SSH from 203.0.113.0

The final status shows SSH traffic on port `22/tcp` denied from `203.0.113.0`.

This rule blocks the selected source address from connecting to the SSH service. It demonstrates how a firewall can restrict access to one service for a particular source address.

The rule was added with:

```bash
sudo ufw deny from 203.0.113.0 to any port 22 proto tcp
```

The address range containing `203.0.113.0` is reserved for documentation examples. It is not normally used as a real public source address. In a real network, replace this example address with the actual address that should be blocked.

## Default Firewall Policies

The verbose status output showed the following policies:

```text
Default: deny (incoming), allow (outgoing), disabled (routed)
```

### Deny incoming traffic by default

The default incoming policy is deny. Incoming connections are blocked unless an explicit rule allows them. This follows a restrictive approach because services must be deliberately allowed before other devices can connect.

### Allow outgoing traffic by default

The default outgoing policy is allow. Applications on the Linux system can initiate outgoing connections unless another firewall rule restricts them. This supports common activities such as software updates and web access.

### Routed traffic is disabled

The status reports routed traffic as disabled. UFW is not configured to forward network traffic between interfaces.

## Firewall Logging

The verbose status output showed:

```text
Logging: on (low)
```

Firewall logging is enabled at the low level. Logs can help administrators review firewall activity and investigate connection problems. The logging level affects how much firewall activity is recorded.

Logging was enabled with:

```bash
sudo ufw logging low
```

## Verification

The active firewall was checked with:

```bash
sudo ufw status verbose
```

The numbered rules were checked with:

```bash
sudo ufw status numbered
```

The verbose status output showed that UFW was active, logging was enabled at the low level, incoming traffic was denied by default, outgoing traffic was allowed by default, and routed traffic was disabled.

The numbered status output confirmed the final active rules for SSH, HTTP, HTTPS, MySQL, and the two selected source addresses. It also showed the IPv6 entries for the general service rules.

## Conclusion

UFW was installed and enabled on the Kali Linux system. The final rules allow SSH, HTTP, and HTTPS traffic, deny incoming MySQL traffic, block all incoming traffic from `192.168.1.100`, and block SSH traffic from `203.0.113.0`.

The verbose status output reports that incoming traffic is denied by default, outgoing traffic is allowed by default, routed traffic is disabled, and logging is enabled at the low level. The numbered status output confirms the final rules and shows IPv6 entries for the general service rules.

The configuration demonstrates how UFW can allow required services while denying other traffic and restricting selected sources. Firewall rules should be reviewed whenever the services or network requirements of the system change. Denied traffic should also be tested from an authorized separate machine, with the method and result documented in the project.
