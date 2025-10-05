# SSH Remote Server Setup

A hands-on project demonstrating Linux server setup and SSH configuration with multiple key pairs for secure remote access on AWS EC2.

## Overview

This project covers the fundamentals of Linux server administration, focusing on SSH key-based authentication, server configuration, and security best practices using AWS EC2 infrastructure.

**Project Page URL:** https://roadmap.sh/projects/ssh-remote-server-setup

## Requirements Met

- ✅ Remote Linux server setup on AWS EC2
- ✅ Created SSH key pair
- ✅ Configured server to accept both SSH keys
- ✅ SSH connection using key path: `ssh -i <path-to-private-key> user@server-ip`
- ✅ SSH config file setup for alias-based connection: `ssh <alias>`
- ✅ **Stretch Goal:** Fail2ban installation and configuration

## Table of Contents

- [Prerequisites](#prerequisites)
- [Server Setup](#server-setup)
- [SSH Key Generation](#ssh-key-generation)
- [Adding Keys to Server](#adding-keys-to-server)
- [SSH Config Setup](#ssh-config-setup)
- [Securing SSH](#securing-ssh)
- [Fail2ban Configuration](#fail2ban-configuration)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- AWS account (Free Tier eligible)
- Basic knowledge of Linux command line
- Understanding of SSH concepts
- Terminal/Command prompt access on your local machine


## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Important Security Note

⚠️ **Never commit private SSH keys to version control!**

This repository should only contain:
- README.md (this file)
- Configuration examples (with sensitive data removed)
- Documentation

---

Made with 🔐 for secure remote server access on AWS EC2