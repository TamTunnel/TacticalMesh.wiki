# Frequently Asked Questions

## General

**What is Apache TacticalMesh?**
An open-source tactical edge networking platform for resilient C2 communications.

**Is this software classified?**
No. Apache TacticalMesh is unclassified, open-source software under Apache 2.0 license.

**Is this ITAR/EAR controlled?**
Users must make their own export control determination. See compliance documentation.

## Security

**What are the default credentials?**
admin / admin123 (password change required on first login)

**What password requirements exist?**
Minimum 8 chars with uppercase, lowercase, digit, and special character.

**Is there rate limiting?**
Yes. 5 login attempts per minute, account locks after 5 failed attempts.

## Deployment

**What platforms are supported?**
Linux (x86, ARM), Docker, Kubernetes. Tested on Raspberry Pi and Ubuntu.

**What databases are supported?**
PostgreSQL (production), SQLite (development/testing).