# Grafana Infrastructure as Code (IAC) Project

This project provides a complete Infrastructure as Code (IAC) solution to deploy, manage, and update a monolithic Grafana instance. The solution leverages Ansible playbooks for automated deployment, backup/restoration, and updates of Grafana, using `rclone` for storage and MySQL as the backend database.

## Project Overview

The Grafana IAC project is designed to make the deployment and maintenance of Grafana simple, repeatable, and scalable. It uses Ansible to automate infrastructure tasks such as setting up Grafana, managing SSL certificates, handling MySQL databases, and configuring Nginx for proxying. This ensures a consistent and reproducible environment, enabling both new deployments and updates with ease.

### Features:
- **Automated Grafana Deployment**: Quickly deploy a Grafana instance with pre-configured settings.
- **Backup and Restore**: Use `rclone` to back up and restore the MySQL database to any supported storage backend (e.g., Backblaze B2, Amazon S3, Google Drive).
- **Version Updates and Plugins**: Update Grafana to the latest version or add new plugins easily.

## Repository Structure

- **deploy.yml**: Playbook for deploying Grafana from scratch.
- **restore.yml**: Playbook for restoring or migrating the Grafana instance, including restoring the MySQL database.
- **update.yml**: Playbook to update Grafana to a new version and add new plugins.
- **vars.yml**: Centralized file containing all variable definitions for configuration.
- **.env**: Environment variables used during deployment for sensitive data.

## Prerequisites

- Ansible installed on your local system.
- Credentials for your chosen storage backend for storing backups. You can use any compatible backend supported by `rclone`.
- Access to a server running Debian (preferably Debian 12) for deploying Grafana.
- MySQL server for the backend database.
- Grafana Admin credentials available through environment variables.

## Environment Variables

Before running any playbooks, make sure to set up the required environment variables as follows:

```bash
export RCLONE_TYPE=your_storage_type
export RCLONE_ACCOUNT=your_storage_account
export RCLONE_KEY=your_storage_key
export RCLONE_TOKEN=your_storage_token
export GRAFANA_DB_USER=your_mysql_username
export GRAFANA_DB_PASSWORD=your_mysql_password
export GRAFANA_ADMIN_USER=your_grafana_admin_username
export GRAFANA_ADMIN_PASSWORD=your_grafana_admin_password
```

Store these environment variables in a `.env` file and source them before running the playbooks:

```bash
source .env
```

## Deployment Instructions

### 1. Deploying Grafana

To deploy Grafana for the first time, use the `deploy.yml` playbook:

```bash
ansible-playbook -i inventory.ini deploy.yml
```

This playbook will:
- Set up a MySQL backend for Grafana.
- Configure SSL with Certbot.
- Deploy Grafana with default plugins.
- Configure Nginx as a reverse proxy for secure access.

### 2. Restoring or Migrating Grafana

If you need to restore a previous backup or migrate Grafana, use the `restore.yml` playbook:

```bash
ansible-playbook -i inventory.ini restore.yml
```

This playbook will:
- Restore the MySQL database from the latest backup available in the configured storage backend.
- Ensure that Grafana is running with the restored data.

### 3. Updating Grafana or Adding Plugins

To update Grafana to a newer version or to add plugins, run the `update.yml` playbook:

```bash
ansible-playbook -i inventory.ini update.yml
```

This playbook will:
- Update Grafana to the specified version in `vars.yml`.
- Install additional plugins as defined in the variables.

## Configuration

All configuration variables are centralized in the `vars.yml` file. This file defines:
- MySQL settings
- Grafana settings (version, domain, etc.)
- Plugins to be installed

Adjust the values in `vars.yml` as needed to customize your deployment.

## Backup Integration

This project uses `rclone` to store backups of the MySQL database. You can configure `rclone` with any supported storage backend (e.g., Amazon S3, Google Drive, or other compatible backends). Ensure that the necessary credentials for your chosen backend are defined in the `.env` file as shown earlier.

## Notes

- **Idempotence**: The playbooks are designed to be idempotent. You can safely re-run them without unintended side effects.
- **SSL Configuration**: The playbooks use Certbot to configure SSL. Ensure your domain is properly configured and reachable for SSL validation.

## Troubleshooting

- **Environment Variables Missing**: If any environment variables are missing, the playbooks may fail. Ensure to source the `.env` file before running the playbooks.
- **Permissions Issues**: Make sure that the user running the playbooks has sufficient privileges on the server, especially for tasks involving SSL or database management.

## Contributing

If you find any issues or have suggestions for improvements, feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License.

