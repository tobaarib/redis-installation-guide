# Redis Installation/Setup Documentation
A comprehensive guide to installing a Production Grade Redis server across Linux (Ubuntu/Debian) systems; covering installation steps, basic configuration, network configuration, security best practices, and memory management.

## Prequisites 
- Ubuntu 22.04 LTS or newer.
- Root or Sudo access.
- At least 4GB of RAM.
- Basic familiarity with Linux command line.

## Installing Redis
### Install prerequisites for adding repositories
```sh
sudo apt-get install lsb-release curl gpg -y 
```

### Add the official Redis GPG key for package verification
```sh
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg  
```

### Update Redis GPG key to allow owner read and write permissions
```sh
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg  
```

### Add the Redis repository to your sources list 
```sh 
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list  
```

### Update package index
```sh
sudo apt update -y
```

### Install Redis 
```sh 
sudo apt install redis -y 
```

### Check Redis Server version
```sh 
redis-server --version 
```

### Check Redis CLI version
```sh 
redis-cli --version 
```

### Verify Redis service status
```sh 
sudo systemctl status redis-server
```

### Test connectivity with a simple ping
```sh 
redis-cli ping
# Expected output: PONG
```

### Enable Redis service to start across reboots
```sh 
sudo systemctl enable redis-server
```

### Verify the Redis service is enabled
```sh 
sudo systemctl is-enabled redis-server
```

## Configuring Redis for Production
### Create a timestamped backup of Redis original configuration
```sh 
sudo cp /etc/redis/redis.conf /etc/redis/redis.conf.backup.$(date +%Y%m%d)
```

### Open the Redis configuration file for editing
```sh 
sudo nano /etc/redis/redis.conf
```

### Apply the following settings
```conf
# Bind to specific interfaces (localhost only for security)
# Change this if Redis needs to accept connections from other hosts
bind 127.0.0.1 ::1

# Use protected mode for additional security when bound to localhost
protected-mode yes

# Set a custom port (default is 6379)
port 6379

# Set the number of databases (default is 16)
databases 16

# Log level: debug, verbose, notice, warning
# Use 'notice' for production to balance information and performance
loglevel notice

# Specify the log file location
logfile /var/log/redis/redis-server.log

# Set the working directory for RDB and AOF files
dir /var/lib/redis

# Daemonize Redis (run as background service)
daemonize yes

# PID file location
pidfile /run/redis/redis-server.pid

# Timeout for idle client connections (0 = no timeout)
# Set to 300 seconds (5 minutes) for production
timeout 300

# TCP keepalive - send keepalive packets every 300 seconds
tcp-keepalive 300
```

### Restart Redis to apply new configuration
```sh 
sudo systemctl restart redis-server
```

### Verify Redis is running with new configuration
```sh 
sudo systemctl status redis-server
```

### Verify Redis is listening on the configured port
```sh
sudo ss -tlnp | grep redis
```

## Persistence Configuration
Redis offers two persistence mechanisms to ensure data durability which are Redis Database Snapshots(RDB) persistence and Append Only File(AOF) persistence. For optimal durability and performance, enable both RDB and AOF:
### Configure RDB and AOF persistence in Redis configuration file 
```sh 
sudo nano /etc/redis/redis.conf
```

### Apply the following RDB and AOF persistence settings 
```conf
# Enable both persistence mechanisms for maximum durability
# RDB provides fast backups and recovery
save 900 1
save 300 10
save 60 10000
dbfilename dump.rdb

# AOF provides minimal data loss (up to 1 second with everysec)
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec
aof-use-rdb-preamble yes
```

### Connect to Redis and check persistence info
```sh 
redis-cli INFO persistence
```

### Check if RDB file exists
```sh 
ls -la /var/lib/redis/dump.rdb
```

### Check if AOF file exists (if enabled)
```sh 
ls -la /var/lib/redis/appendonly.aof
```

### Force a manual RDB save to test
```sh 
redis-cli BGSAVE
```

### Check the last save timestamp
```sh 
redis-cli LASTSAVE
```

## Security Hardening
By default, Redis has no authentication, making security configuration is essential.
### Setting a strong password for Redis authentication
```sh 
sudo nano /etc/redis/redis.conf
```

### Apply the following settings, set a strong password and master password 
```conf
# Use a strong, random password (at least 32 characters recommended)
requirepass your_very_strong_password_here_at_least_32_chars

# Also set the master password if this is a replica
masterauth your_very_strong_password_here_at_least_32_chars
```

### Restart Redis to apply password
```sh 
sudo systemctl restart redis-server
```

### This should fail without authentication
```sh 
redis-cli ping
# Output: (error) NOAUTH Authentication required.
```

### Authenticate and run commands
```sh 
redis-cli -a your_password ping
# Output: PONG
```

### Or authenticate after connecting
```sh 
redis-cli
AUTH your_password
ping
# Output: PONG
```

### Disabling Dangerous Commands
This section entails renaming or disabling commands that could be dangerous in production, disable these commands in the Redis configuration file.
#### Open Redis configuration file
```sh 
sudo nano /etc/redis/redis.conf
```

#### Apply the follwing settings
```conf 
Copy
# Rename dangerous commands to prevent accidental execution
# Use empty string "" to completely disable the command

# Disable FLUSHDB and FLUSHALL (delete all data)
rename-command FLUSHDB ""
rename-command FLUSHALL ""

# Rename DEBUG command
rename-command DEBUG "DEBUG_a1b2c3d4e5f6"

# Rename CONFIG command to prevent configuration changes
rename-command CONFIG "CONFIG_x9y8z7w6v5u4"

# Rename SHUTDOWN to prevent accidental shutdowns
rename-command SHUTDOWN "SHUTDOWN_m3n4o5p6q7r8"

# Disable KEYS command (can cause performance issues)
rename-command KEYS "KEYS_disabled_s1t2u3v4"
```

### Network Security
This section entails configuring network settings to minimize attack surface, setting up UFW(Uncomplicated Firewall rules) for Redis, and enabling TLS encryption for production environments with external access.
#### Configuring network Settings to minimize attack surface 
```sh 
sudo nano /etc/redis/redis.conf
```

#### Apply the following settings 
- 192.168.1.100 is the private IP of your Redis Server your local network and it allows other applications or devices on your local network to connect to the Redis server.
- 127.0.0.1 is the default loopback IP address of your machine hosting the Redis Server, which allows applications running on the machine as Redis to connect.
```conf 
# If external access is needed, bind to specific interface
 bind 192.168.1.100 127.0.0.1

# Enable protected mode (blocks external connections without password)
protected-mode yes

# Disable public access to Redis if not needed
# Only use this in a secured network environment
```

#### Firewall Configuration 
Setting up UFW(Uncomplicated Firewall) rules for Redis:
```sh
# Enable UFW if not already enabled
sudo ufw enable
```

```sh
# Allow Redis only from specific IP addresses (recommended)
sudo ufw allow from 192.168.1.0/24 to any port 6379 proto tcp comment 'Redis access from local network'
```

```sh
# Or allow from a specific server
sudo ufw allow from 10.0.0.5 to any port 6379 proto tcp comment 'Redis access from app server'
```

```sh
# Deny Redis port from all other sources (default behavior if not explicitly allowed)
sudo ufw status
```

```sh
# Check the rules
sudo ufw status numbered
```

#### TLS/SSL Encryption
For production environments with external access, enable TLS encryption: 
```sh 
# Generate self-signed certificates (use proper CA-signed certs for production)
sudo mkdir -p /etc/redis/tls
cd /etc/redis/tls
```

```sh 
# Generate private key and certificate
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout redis.key \
  -out redis.crt \
  -subj "/CN=redis.local"
```

```sh 
# Generate DH parameters for additional security
sudo openssl dhparam -out redis-dh.pem 2048
```

```sh 
# Set proper permissions
sudo chown redis:redis /etc/redis/tls/*
sudo chmod 600 /etc/redis/tls/redis.key
```

##### Open the Redis configuration file and add TLS configuration
```sh 
sudo nano /etc/redis/redis.conf
```

```conf
# TLS/SSL Configuration
tls-port 6380
port 0  # Disable non-TLS port

# Certificate and key files
tls-cert-file /etc/redis/tls/redis.crt
tls-key-file /etc/redis/tls/redis.key

# DH parameters file
tls-dh-params-file /etc/redis/tls/redis-dh.pem

# Require clients to authenticate with certificates (optional)
# tls-auth-clients yes
# tls-ca-cert-file /etc/redis/tls/ca.crt

# TLS protocols (disable older, insecure protocols)
tls-protocols "TLSv1.2 TLSv1.3"

# Prefer server ciphers
tls-prefer-server-ciphers yes
```

##### Connect to Redis using TLS
```sh 
# Connect using TLS
redis-cli --tls --cert /etc/redis/tls/redis.crt --key /etc/redis/tls/redis.key -p 6380
```

```sh
# If using self-signed certificates
redis-cli --tls --insecure -p 6380
```

### Memory Management
Proper memory management prevents Redis from consuming all available system memory and ensures stable operation.
#### Configure Memory Limits by setting memory limits and eviction policies in Redis configuration file 
```sh 
sudo nano /etc/redis/redis.conf
```

```conf 
# Maximum memory Redis can use (adjust based on your server)
# Set to 75% of available RAM, leaving room for OS and other processes
maxmemory 2gb

# Memory eviction policy when maxmemory is reached
# Options:
# - volatile-lru: Evict keys with expiration set, least recently used first
# - allkeys-lru: Evict any key, least recently used first (recommended for cache)
# - volatile-lfu: Evict keys with expiration, least frequently used first
# - allkeys-lfu: Evict any key, least frequently used first
# - volatile-random: Evict random keys with expiration set
# - allkeys-random: Evict random keys
# - volatile-ttl: Evict keys with shortest TTL first
# - noeviction: Return errors when memory limit is reached
maxmemory-policy allkeys-lru

# Number of samples to check for LRU/LFU eviction (higher = more accurate but slower)
maxmemory-samples 10
```

#### Monitor Memory Usage 
```sh 
# Check memory usage summary
redis-cli INFO memory
```

```sh 
# Get detailed memory statistics
redis-cli MEMORY STATS
```

```sh 
# Check memory usage of a specific key
redis-cli MEMORY USAGE mykey
```

```sh 
# Get memory doctor recommendations
redis-cli MEMORY DOCTOR
```

#### Optimize system settings for Redis 
```sh 
# Configure overcommit memory (prevents OOM killer issues)
echo 'vm.overcommit_memory = 1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

```sh 
# Disable Transparent Huge Pages (can cause latency issues)
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/defrag
```

```sh 
# Make THP settings persistent across reboots
sudo bash -c 'cat >> /etc/rc.local << EOF
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
EOF'
```

```sh 
# Increase maximum number of connections
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```