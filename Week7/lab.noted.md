# Week 7 Laboratory Report — Configuring and Securing Network Services

**Course:** IT 123 — System Administration and Maintenance
**Student:** Natasha Nicole Remoto (Tashang)
**Scenario:** Acting as system administrator for a small office network, this exercise configures an Ubuntu Server VM so employees receive addresses automatically, the company website is hosted internally under a custom domain, and file sharing is available over FTP but limited to the local network.

## Environment

The lab used an Ubuntu Server VM (VirtualBox) with a static IP already assigned on `enp0s3`. `ip addr` and a `ping -c 2 192.168.1.1` confirmed the interface was up at `192.168.1.150/24` with the gateway reachable before any services were touched.

Because host-to-guest clipboard sharing was not available for this session, none of the configuration files below were written by pasting into `nano`. Every file was instead built directly from the command line with `printf` piped into the target path, which avoided the repeated line-wrapping and partial-paste errors that come from retyping long configs by hand into an editor.

## Task 1 — DNS Zone for company.local

BIND9 was already installed. The zone was declared in `/etc/bind/named.conf.local`:

```
zone "company.local" {
    type master;
    file "/etc/bind/db.company.local";
};
```

The first attempt at this file pointed to `etc/bind/db.company.local` (missing the leading slash), which was caught and corrected before saving, since a relative path here would have caused BIND to look in the wrong location for the zone data.

The guide's suggested shortcut of copying `/etc/bind/db.local` as a starting template did not work on this install — that file does not exist in this version of the `bind9` package (`ls /etc/bind/` showed only `named.conf`, `named.conf.local`, `named.conf.options`, `named.conf.root-hints`, and `rndc.key`). The zone file was written directly instead:

```
sudo bash -c 'printf "%s\n" "\$TTL 604800" "@ IN SOA ns1.company.local. admin.company.local. (2 604800 86400 2419200 604800)" "@ IN NS ns1.company.local." "ns1 IN A 192.168.1.150" "www IN A 192.168.1.150" > /etc/bind/db.company.local'
```

One retyped attempt at the SOA line briefly introduced a comma instead of a period (`ns1.company,local.`) and dropped the space between the two host names — both were fixed in place with `sed` rather than rewriting the whole file:

```
sudo sed -i 's/company,local/company.local/' /etc/bind/db.company.local
sudo sed -i 's/local.admin/local. admin/' /etc/bind/db.company.local
```

After `sudo systemctl restart bind9`, resolution was confirmed:

```
nslookup www.company.local 127.0.0.1
```

which returned `192.168.1.150`, shown below.


## Task 2 — DHCP Range 192.168.1.160–192.168.1.170

`isc-dhcp-server` was confirmed already installed. The subnet block was appended to the existing `/etc/dhcp/dhcpd.conf` rather than overwriting the file, so the default commented-out examples stayed intact above it:

```
sudo bash -c 'printf "%s\n" "subnet 192.168.1.0 netmask 255.255.255.0 {" "    range 192.168.1.160 192.168.1.170;" "    option routers 192.168.1.1;" "    option domain-name-servers 8.8.8.8, 8.8.4.4;" "    option domain-name \"company.local\";" "}" >> /etc/dhcp/dhcpd.conf'
```

The service was restarted and checked:

```
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

Status came back `active (running)`, correctly listening on `enp0s3` for the `192.168.1.0/24` subnet with no errors in the startup log.


## Task 3 — Apache Intranet Page

Apache was already installed. The default `/var/www/html/index.html` was replaced in one step:

```
sudo bash -c 'printf "%s\n" "<!DOCTYPE html>" "<html><head><title>Company Intranet</title></head>" "<body style=\"text-align:center; margin-top:100px; font-family:Arial;\">" "<h1>Welcome to Company Intranet</h1>" "<p>Server IP: 192.168.1.150</p>" "</body></html>" > /var/www/html/index.html'
```

Loading `http://192.168.1.150` in Firefox from inside the VM's desktop session confirmed the custom page displaying "Welcome to Company Intranet" and the server IP in place of the default Apache landing page.


## Task 4 — FTP Restricted to the LAN

`vsftpd` was already installed. Two directives were appended to `/etc/vsftpd.conf`:

```
sudo bash -c 'printf "%s\n" "write_enable=YES" "listen_address=192.168.1.150" >> /etc/vsftpd.conf'
```

`write_enable=YES` permits uploads, and `listen_address=192.168.1.150` binds the FTP daemon to the server's LAN interface rather than all interfaces, which is what limits access to local network clients. After `sudo systemctl restart vsftpd`, a login was attempted from the same machine:

```
ftp 192.168.1.150
```

The first login attempt failed with `530 Login incorrect` due to a mistyped password; a second retry with the `student` account's correct password succeeded, returning `230 Login successful.` and dropping into an active `ftp>` session before exiting with `bye`.


## Firewall Hardening

UFW was configured to allow only the ports these services actually need, closing everything else by default:

```
sudo ufw allow 22/tcp
sudo ufw allow 53/tcp
sudo ufw allow 80/tcp
sudo ufw allow 21/tcp
sudo ufw enable
sudo ufw status
```

The final status confirms all four rules active for both IPv4 and IPv6, with the firewall enabled and set to persist on startup.


## Verification Screenshots

All five verification steps — DNS resolution, DHCP service status, the Apache intranet page, the FTP login, and the final UFW status — are combined into a single labeled image below.

![All Week 7 verification screenshots](screenshot/screenshot.png)

## Summary

All four services were configured and independently verified rather than only assumed working from their config files: DNS resolves the internal domain, DHCP is live on the assigned range, Apache serves the required intranet page, and FTP accepts authenticated LAN connections. The firewall was then tightened to expose only the ports those four services need. Both required services (DNS, Apache) and both optional ones (DHCP, FTP) are complete for this deliverable.
