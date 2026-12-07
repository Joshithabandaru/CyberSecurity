# AWS EC2 Direct Root Login via SSH

## Project Overview
This project demonstrates how to launch an Ubuntu EC2 instance on AWS Academy and configure direct root login through SSH password authentication. The practical uses AWS EC2, Ubuntu Server, MobaXterm, and SSH configuration.

## Objectives
- Launch and configure an Ubuntu EC2 instance.
- Connect to the instance using MobaXterm and an SSH key pair.
- Configure SSH server settings for root login.
- Set a root password and verify direct root access.
- Understand SSH authentication and Linux file permissions.

## Technologies Used
- **Cloud Platform:** AWS Academy / Amazon EC2
- **Operating System:** Ubuntu Server
- **Remote Access:** SSH
- **SSH Client:** MobaXterm
- **Configuration:** Linux terminal and SSH daemon

## Implementation Steps
1. Start the AWS Academy sandbox and open the AWS Management Console.
2. Launch an Ubuntu EC2 instance and configure its key pair and security group.
3. Connect to the instance as the default `ubuntu` user using MobaXterm.
4. Switch to the root account and configure the required SSH directory permissions.
5. Edit `/etc/ssh/sshd_config` to enable root login and password authentication for the lab.
6. Set the root password and validate the SSH configuration.
7. Restart the SSH service and connect using the `root` username.
8. Run `whoami` to verify the login identity.

## Commands Used

| Command | Purpose |
|---|---|
| `sudo su` | Switch to the root shell |
| `chmod 700 /root/.ssh` | Restrict access to the root SSH directory |
| `chmod 600 /root/.ssh/authorized_keys` | Set permissions for the authorized keys file |
| `nano /etc/ssh/sshd_config` | Edit SSH server configuration |
| `sshd -t` | Validate SSH configuration syntax |
| `passwd root` | Set the root account password |
| `systemctl restart ssh` | Restart the SSH service |
| `whoami` | Verify the current user |

## Outcome
Successfully demonstrated direct root login to the Ubuntu EC2 instance through SSH password authentication. The `whoami` command returned `root`, confirming the login identity.

## Security Considerations
Direct root login with password authentication is intended only for a controlled lab demonstration. It is not recommended for public production servers.

- Prefer SSH key authentication and the normal Ubuntu user with `sudo`.
- Restrict SSH access to trusted IP addresses.
- Never upload private keys, passwords, or AWS credentials to GitHub.
- After the lab, restore safer SSH settings and verify that the configuration works.

## Learning Outcomes
- Understanding EC2 instance creation and cloud access.
- Practical experience with SSH and MobaXterm.
- Configuring Linux users, permissions, and SSH authentication.
- Troubleshooting SSH configuration errors.

## Documentation
See [`AWS_EC2_Root_Login.pdf`](AWS_EC2_Root_Login.pdf) for the detailed practical procedure and screenshots.
