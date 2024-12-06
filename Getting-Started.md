# Getting Started

## Prerequisites
To replicate the project, ensure you have the following tools and environments:
- **Wazuh**: For endpoint monitoring and threat detection.
- **ClamAV**: To provide antivirus protection.
- **OpenSSL**: For encryption and TLS setup.
- **OpenVPN**: To establish secure remote access.
- **Wireshark**: For network traffic analysis.
- **Linux/Ubuntu VM**: Recommended for a safe and controlled testing environment.

## Cloning the Repository
1. Clone the repository using the following commands:
    ```bash
    git clone https://github.com/your-username/home-office-security.git
    cd home-office-security
    ```

2. Review the folder structure and documentation in `/docs/` for detailed setup steps.

## Setting Up the Environment
1. Install the required tools:
    ```bash
    sudo apt update
    sudo apt install clamav openssl openvpn wireshark
    ```
2. Follow the scripts and configuration files in `/scripts/` and `/config/` to set up the environment.
