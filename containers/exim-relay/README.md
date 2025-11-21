# Debian Exim mail relay

## Generate RSA2048 DKIM key pair

```bash
mkdir -p dkim && cd dkim
openssl genrsa -out dkim-private.key 2048
openssl rsa -in dkim-private.key -pubout -out dkim-public.key
openssl rsa -in dkim-private.key -pubout -outform DER |
  base64 |
  tr -d '\n' |
  awk '{print "v=DKIM1; k=rsa; p=" $0}' > dkim-zone.conf
```

## Create and Sign domain certificate (acme.sh/)

Add an environment variable entries for DNS provider in `.envrc` or `docker-compose.yaml` e.g.

```yaml
    environment:
      - Namecom_Username=...
      - Namecom_Token=...
```

[acme.sh DNS API Documentation](https://github.com/acmesh-official/acme.sh/wiki/dnsapi#dns_namecom)

```bash
# Name.com DNS API provider. Set EnvVars in .envrc
acme.sh --issue --dns dns_namecom -d relay.besafety.co.uk --server letsencrypt
```

## Update Dockerfile and exim.conf

```bash

# Update Exim root email address
sed 's/root@besafety.co.uk/root@example.com/g' < Dockerfile > Dockerfile

# Change cert path in Exim config
sed 's/relay.besafety.co.uk_ecc\/fullchain.cer/example.com\/exim.cer'\
  < conf/exim.conf > conf/exim.conf
sed 's/relay.besafety.co.uk_ecc\/relay.besafety.co.uk.key/example.com\/exim.key'\
  < conf/exim.conf > conf/exim.conf

# MTA hostname and domain
sed 's/relay.besafety.co.uk/relay.example.com/g' < conf/exim.conf > conf/exim.conf
sed 's/besafety.co.uk/example.com/g' < conf/exim.conf > conf/exim.conf
```
