# Fingerprint Attendance System – Setup Guide (Linux)

This document explains how to set up and run the Fingerprint Attendance System on a Linux laptop (Ubuntu recommended). The steps are written so that even a non-technical user can follow them by copying and pasting commands exactly as shown.

---

## Part 0 – Prerequisites

Before starting, ensure the following:

* A Linux laptop (Ubuntu 20.04+ recommended)
* Stable internet connection
* ZKTeco SLK20R fingerprint scanner
* The project folder is already copied or cloned onto your computer

---

## Part 1 – Install Required System Software (One-Time Setup)

### 1. Open the Terminal

Press:

```
Ctrl + Alt + T
```

---

### 2. Install Docker

Run the following commands:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
```

---

### 3. Allow Docker to Run Without Password

```bash
sudo usermod -aG docker $USER
```

**Important:** Log out and log back in (or restart your computer) after running this command.

---

### 4. Verify Docker Installation

```bash
docker --version
docker compose version
```

If both commands show version information, Docker is installed correctly.

---

## Part 2 – Open the Project Folder

Navigate to the project directory. Example:

```bash
cd ~/fingerprint/attendancedeviceintegration/web
```

(If the project is located elsewhere, adjust the path accordingly.)

---

## Part 3 – Configure Fingerprint Scanner Access (One-Time per Laptop)

This step is required so the system can access the fingerprint scanner.

### 1. Run the Host Setup Script

```bash
./scripts/host-setup.sh
```

You may be asked for your computer password. This is normal.

---

### 2. Reconnect the Fingerprint Scanner

Physically unplug the fingerprint scanner from the USB port and plug it back in.

---

### 3. Verify Scanner Detection

```bash
lsusb
```

You should see a line mentioning **ZKTeco SLK20R**. If not, check the USB cable and try again.

---

## Part 4 – Start the Application Using Docker

### 1. Build the Containers

```bash
docker compose build
```

This may take several minutes the first time.

---

### 2. Start the Containers

```bash
docker compose up -d
```

---

### 3. Verify Containers Are Running

```bash
docker ps
```

You should see at least the following containers:

* `jambura_app`
* `mysql_ahmed`

---

## Part 5 – Set Up the Database (Migrations)

Run the database migration script:

```bash
./app-run.sh run migration
```

Wait until you see a confirmation message indicating migrations have completed.

---

## Part 6 – Create the Default Administrator Account

Run the following command:

```bash
./app-run.sh add super-user
```

This creates a default administrator account. This step only needs to be done once.

---

## Part 7 – Verify Fingerprint Scanner Operation (Critical Check)

Run this command to ensure the scanner works correctly:

```bash
docker exec -it jambura_app bash -lc 'su -s /bin/bash -c "/usr/local/bin/zkfinger capture" www-data'
```

You should see a message prompting you to place a finger on the scanner. If this works, the system is correctly configured.

---

## Part 8 – Access the Application

Open a web browser and go to:

```
http://localhost:7000
```

Log in using the administrator credentials provided by the system administrator.

---

## Part 9 – Daily Usage

### Start the System

```bash
docker compose up -d
```

### Stop the System

```bash
docker compose down
```

### Check System Health

```bash
./scripts/doctor.sh
```

---

## Common Issues and Solutions

### Fingerprint Capture Fails

Re-run the host setup script and reconnect the scanner:

```bash
./scripts/host-setup.sh
```

---

### Application Does Not Open in Browser

Ensure containers are running:

```bash
docker ps
```

If not running:

```bash
docker compose up -d
```

---

### Database Errors

Re-run migrations:

```bash
./app-run.sh run migration
```

---

## Summary

### First-Time Setup

1. Install Docker
2. Run `scripts/host-setup.sh`
3. Build and start containers
4. Run database migrations
5. Create the administrator account

### Daily Operation

1. Plug in the fingerprint scanner
2. Start containers with `docker compose up -d`
3. Open the application in a browser

---

This guide is intended to provide a stable, repeatable setup process for the Fingerprint Attendance System on Linux systems.
