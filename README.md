# Nextcloud Deployment with Docker Compose

A self-hosted Nextcloud instance with Redis caching and MariaDB database using Docker Compose.

## 📋 Overview

This deployment includes:
- **Nextcloud** - Self-hosted file sharing and collaboration platform
- **MariaDB** - Database for Nextcloud
- **Redis** - In-memory cache for performance optimization

## 🚀 Quick Start

1. **Clone or download this repository:**
   ```bash
   git clone https://github.com/Shillgit/Nextcloud-deployment
   cd Next-Cloud
   ```

2. **Start the services:**
   ```bash
   docker compose up -d
   ```

3. **Check if containers are running:**
   ```bash
   docker compose ps
   ```

## 🌐 Access Nextcloud

### Local Access (Windows Machine)
- **URL:** `http://localhost`
- Use this if accessing from the same Windows machine

### Network Access (Mobile/Other Devices)
- **URL:** `http://192.168.1.230` (replace with your machine's IP)
- Both devices must be on the same WiFi network

### Find Your Server IP
```powershell
ipconfig
```
Look for the IPv4 Address under your WiFi adapter (usually `192.168.x.x`)

## 📝 Initial Setup

1. Open Nextcloud in your browser
2. Create an admin account
3. Wait for the installation to complete
4. Configure your username and password
