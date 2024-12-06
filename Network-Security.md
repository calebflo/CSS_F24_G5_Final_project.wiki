# Network Security

## Tools Used
1. **OpenVPN**: For establishing a secure VPN connection.
2. **UFW**: To configure firewall rules.

## Implementation Steps
1. **Set Up OpenVPN**:
   - Install OpenVPN:

     sudo apt install openvpn

   - Use the provided configuration files in `/config/` to set up the VPN server.
2. **Configure UFW**:
   - Allow necessary ports and block unauthorized traffic:

     sudo ufw allow 22/tcp
     sudo ufw allow 1194/udp
     sudo ufw enable