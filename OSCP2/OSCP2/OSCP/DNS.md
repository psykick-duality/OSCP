
Each domain can use different types of DNS records. Some of the most common types of DNS records include:

- **NS**: Nameserver records contain the name of the authoritative servers hosting the DNS records for a domain.
- **A**: Also known as a host record, the "_a record_" contains the IPv4 address of a hostname (such as www.megacorpone.com).
- **AAAA**: Also known as a quad A host record, the "_aaaa record_" contains the IPv6 address of a hostname (such as www.megacorpone.com).
- **MX**: Mail Exchange records contain the names of the servers responsible for handling email for the domain. A domain can contain multiple MX records.
- **PTR**: Pointer Records are used in reverse lookup zones and can find the records associated with an IP address.
- **CNAME**: Canonical Name Records are used to create aliases for other host records.
- **TXT**: Text records can contain any arbitrary data and be used for various purposes, such as domain ownership verification

## DNS Brute-forcing

```
for ip in $(cat list.txt); do host $ip.megacorpone.com; done
```

### Reverse DNS Lookups
```
for ip in $(seq 200 254); do host 51.222.169.$ip; done | grep -v "not found"
```

```
host 51.222.169.1
```

### Using DNSRecon for a Standard Scan
```
dnsrecon -d megacorpone.com -t std
```

### DNSEnum
```
dnsenum megacorpone.com
```

