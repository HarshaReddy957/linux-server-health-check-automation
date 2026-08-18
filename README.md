# Linux Server Health Check Automation

## Project Overview

Linux server health checks are often performed manually by logging into servers and executing multiple commands to check CPU, memory, disk usage, uptime, load average, and running processes.

This project automates the Linux server health check process using Ansible.

The automation collects server health information from multiple Linux servers, generates an HTML report, and is designed to send the report through email.

## Requirements

The automation should collect:

- CPU utilization
- Memory utilization
- Disk utilization
- Server uptime
- Load average
- Top 5 CPU-consuming processes
- Generate an HTML health report
- Send the report through email

## Technologies Used

- Linux
- Ansible
- YAML
- Jinja2
- Shell commands
- HTML
- SMTP

## Architecture

Ansible Control Node
        |
        v
Ansible Playbook
        |
        +----------------+
        |                |
        v                v
   Linux Server 1   Linux Server 2
        |                |
        +----------------+
                 |
                 v
          Health Metrics
                 |
                 v
            HTML Report
                 |
                 v
              Email

## Project Structure

```text
linux-server-health-check-automation/
│
├── README.md
├── inventory
├── health_check.yml
├── health_report.j2
├── group_vars/
│   └── linux_servers.yml
├── reports/
│   └── .gitkeep
└── .gitignore