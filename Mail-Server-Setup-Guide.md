# Mail Server Setup Guide

Before hosting email for a domain, several DNS records and server settings should be configured correctly to ensure reliable email delivery and improve deliverability.

## Mail Server Hostname

A mail server should have a valid fully qualified domain name (FQDN), for example:

```text
mail.example.com
```

The hostname should:

- Resolve to the server's public IP address.
- Be used as the SMTP server hostname (HELO/EHLO).
- Match the server's PTR (reverse DNS) record whenever possible.

Example:

```text
mail.example.com
        ↓
203.0.113.10

203.0.113.10
        ↓
mail.example.com
```

Many receiving mail systems perform hostname validation before evaluating SPF, DKIM, or DMARC policies. An invalid or poorly configured SMTP hostname may negatively affect email deliverability even when other DNS records are configured correctly.

## Reverse DNS (PTR)

If possible, configure a PTR (reverse DNS) record for the server's public IP address.

Example:

```text
203.0.113.10
    ↓
mail.example.com
```

The hostname returned by the PTR record should resolve back to the same IP address.

## MX Records

Domains hosting local mailboxes should have MX records that point to the mail server.

Example:

```text
example.com
    MX 10 mail.example.com

mail.example.com
    A 203.0.113.10
```

Without a valid MX record, incoming email delivery may fail.

## SPF

Publish an SPF record identifying which servers are allowed to send email on behalf of the domain.

Example:

```text
v=spf1 mx -all
```

SPF helps receiving servers verify that messages originate from authorized mail servers.

## DKIM

Generate and publish a DKIM public key for each sending domain.

Example:

```text
selector1._domainkey.example.com
```

DKIM allows receiving servers to verify that messages were authorized by the sending domain and that message content has not been modified after signing.

## DMARC

Publish a DMARC policy to define how receiving servers should handle messages that fail SPF and DKIM validation.

Example:

```text
_dmarc.example.com

v=DMARC1; p=quarantine;
```

DMARC improves protection against domain spoofing and provides reporting capabilities.

## TLS Certificates

Configure trusted TLS certificates for services exposed to users:

```text
SMTPS
POP3S
IMAPS
HTTPS Administration UI
```

Certificates issued by a publicly trusted Certificate Authority are recommended for production environments.

## Firewall Configuration

Ensure the required ports are accessible:

```text
25    SMTP
465   SMTPS
110   POP3
995   POP3S
143   IMAP
993   IMAPS
5001  Web Administration UI / REST API
```

Only expose services required by your deployment.

## Blacklist Checks

Before using a public mail server, verify that the server IP address is not listed in common DNS block lists (DNSBLs).

A correctly configured server can still experience delivery problems if its public IP address has a poor reputation.

## Deliverability Testing

After configuration:

- Verify hostname configuration.
- Verify PTR records.
- Verify MX records.
- Verify SPF records.
- Verify DKIM signing.
- Verify DMARC policy.
- Verify TLS certificates.
- Test message delivery to major providers such as Gmail, Outlook, and Yahoo.

## Summary

A production-ready mail server should have:

✅ Valid SMTP hostname (HELO/EHLO)

✅ Matching PTR record

✅ MX records for hosted domains

✅ SPF records

✅ DKIM signing

✅ DMARC policy

✅ Trusted TLS certificates

✅ Open firewall ports

✅ Clean IP reputation