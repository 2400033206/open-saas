# DNS Configuration for Open SaaS Deployment

This guide covers special DNS configuration steps required when deploying Open SaaS applications to production.

## Overview

When deploying an Open SaaS app to production, DNS configuration is critical for:
- Routing traffic to your deployed application
- Setting up SSL/TLS certificates
- Email delivery (if using custom domain)
- Subdomain routing for multi-tenant applications

## DNS Setup Steps

### 1. Point Your Domain to Your Server

After deploying your app (e.g., on Railway or Fly.io), you need to point your domain to the deployed server:

- **A Record**: Point your domain to the server's IP address
  - Name: `@` or your domain name
  - Type: A
  - Value: Your server's IP address from your hosting provider

- **CNAME Record**: For subdomains
  - Name: `www` or desired subdomain
  - Type: CNAME
  - Value: Your main domain or server address

### 2. SSL/TLS Certificate Setup

Most hosting providers (Railway, Fly.io) offer automatic HTTPS setup. However, for custom domains:

- Configure your DNS provider to allow automatic certificate verification
- For Let's Encrypt (commonly used), ensure DNS records are accessible
- Add CAA records if needed for certificate authority authorization

### 3. Email Domain Configuration (if applicable)

If sending emails from a custom domain:

- **MX Records**: For receiving emails
- **SPF Records**: For sender verification
- **DKIM Records**: For domain key identification
- **DMARC Policy**: For email authentication policy

### 4. Verify DNS Propagation

DNS changes can take 24-48 hours to fully propagate:

```bash
# Check DNS propagation
dig yourdomain.com
nslookup yourdomain.com
```

## Common DNS Providers

- Vercel
- Netlify
- Namecheap
- GoDaddy
- Route 53 (AWS)
- Cloudflare
- DigitalOcean Domains

## Troubleshooting

- Check DNS records are correct with `dig` or `nslookup`
- Allow 24-48 hours for DNS propagation
- Verify hosting provider requirements for DNS setup
- Check firewall rules on your server
- Ensure SSL certificate is properly configured

## References

- [Wasp Deployment Documentation](https://wasp-lang.io/docs/advanced/deployment/overview)
- [Railway DNS Setup](https://docs.railway.app/)
- [Fly.io DNS Setup](https://fly.io/docs/)
