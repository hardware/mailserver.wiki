## Setup :

Put your dns zone file in `/mnt/docker/nsd/zones/db.domain.tld`

Example :

```
$ORIGIN domain.tld.
$TTL 7200

; SOA

@       IN      SOA    ns1.domain.tld. hostmaster.domain.tld. (
                                        2016020202 ; Serial
                                        7200       ; Refresh
                                        1800       ; Retry
                                        1209600    ; Expire
                                        86400 )    ; Minimum

; NAMESERVERS

@                   IN                NS                   ns1.domain.tld.

; A RECORDS

@                   IN                A                    IPv4
hostname            IN                A                    IPv4
ns1                 IN                A                    IPv4

; CNAME RECORDS

www                 IN                CNAME                hostname

; MAIL RECORDS

mail                IN                A                    SERVER_IPV4

@                   IN                MX          10       mail.domain.tld.

@                   IN                TXT                  "v=spf1 a mx ip4:SERVER_IPV4 ~all"

mail._domainkey     IN                TXT                  "v=DKIM1; k=rsa; p=DKIM Public Key"

_dmarc              IN                TXT                  "v=DMARC1; p=reject; rua=mailto:postmaster@domain.tld; ruf=mailto:admin@domain.tld; fo=0; adkim=s; aspf=s; pct=100; rf=afrf; sp=reject"
...
```

Put nsd config in `/mnt/docker/nsd/conf/nsd.conf` : 

Example :

```yaml
server:
  server-count: 1
  ip4-only: yes
  hide-version: yes
  identity: ""
  zonesdir: "/zones"

remote-control:
  control-enable: yes

zone:
  name: domain.tld
  zonefile: db.domain.tld.signed
  notify: ip_of_secondary_public_server NOKEY
  provide-xfr: ip_of_secondary_public_server NOKEY

# "ip_of_secondary_public_server" can be your registrar's nameserver IP
```

Check your zone and nsd configuration :

```
cd /mnt/docker/nsd
docker run --rm -v `pwd`/zones:/zones -ti hardware/nsd-dnssec nsd-checkzone domain.tld /zones/db.domain.tld
docker run --rm -v `pwd`/conf:/etc/nsd -ti hardware/nsd-dnssec nsd-checkconf /etc/nsd/nsd.conf
```

Run !

```
docker-compose up -d nsd
```

## DNSSEC configuration :

Look at : https://github.com/hardware/nsd-dnssec