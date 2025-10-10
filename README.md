# Devopsfetch
DevOpsFetch

DevOpsFetch is a command-line tool for server information retrieval and monitoring. It helps DevOps engineers collect and display essential system information such as active ports, Docker containers, Nginx configurations, user logins, and logs over time. It also includes a systemd service for continuous monitoring with logging and log rotation.

 Features

Ports

List all active ports and services (-p or --port)

Get details for a specific port (-p <port_number>)

Docker

List all Docker images and containers (-d or --docker)

Get detailed information about a specific container (-d <container_name>)

Nginx

Display all Nginx domains and their ports (-n or --nginx)

Show full configuration for a specific domain (-n <domain>)

Users

List all users and their last login times (-u or --users)

Get details for a specific user (-u <username>)

Time Range Logs

Display logs within a specified time range (-t <start> <end>)

Monitoring Service

Continuous monitoring with logging (systemd service)

Log rotation with a rotating file handler

Help

View all available options (-h or --help)

 Installation
Prerequisites

Linux server (Ubuntu recommended)

Python 3.x

docker, nginx, and prettytable Python library

Steps
# Clone the repository
git clone https://github.com/<your-username>/devopsfetch.git
cd devopsfetch

# Make scripts executable
chmod +x devopsfetch.py install.sh

# Run installer (installs dependencies + sets up service)
sudo ./install.sh

🛠 Usage

Run devopsfetch.py directly:

# List all active ports
sudo ./devopsfetch.py -p  

# Show details for specific port
sudo ./devopsfetch.py -p 80  

# Docker info
sudo ./devopsfetch.py -d  

# Specific container
sudo ./devopsfetch.py -d <container_id>  

# Nginx domains and ports
sudo ./devopsfetch.py -n  

# Specific domain configuration
sudo ./devopsfetch.py -n example.com  

# List all users and last login
sudo ./devopsfetch.py -u  

# Specific user details
sudo ./devopsfetch.py -u root  

# Logs within a time range
sudo ./devopsfetch.py -t "2025-10-01" "2025-10-05"  

# Help
./devopsfetch.py -h

 Monitoring Service

DevOpsFetch can run as a systemd service for continuous monitoring.

Check status
sudo systemctl status devopsfetch

View logs
sudo tail -f /var/log/devopsfetch/devopsfetch.log

Restart service
sudo systemctl restart devopsfetch

 Example Output
Ports (-p)
Netid  State   Local Address:Port   Peer Address:Port   Process
tcp    LISTEN  0.0.0.0:22           0.0.0.0:*           users:(("sshd",pid=1024,fd=3))

Docker (-d)
=== Docker Images ===
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    abcd1234efgh   2 weeks ago    133MB

=== Docker Containers ===
CONTAINER ID   IMAGE    STATUS       PORTS   NAMES
f1a23bc4d567   nginx    Up 5 hours   80/tcp  webserver

 Logging & Rotation

Logs stored at:

/var/log/devopsfetch/devopsfetch.log


Automatic rotation enabled (max size = 5MB, 5 backups kept).

 Documentation

Installation & setup → Installation section

Usage examples → Usage section

Logging mechanism → Monitoring section

 Contributing

Fork the repo

Create a new branch (git checkout -b feature-name)

Commit changes (git commit -m "Added feature XYZ")

Push branch (git push origin feature-name)

Create a pull request

 License

This project is licensed under the MIT License.
