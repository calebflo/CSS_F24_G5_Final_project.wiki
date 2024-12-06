# Endpoint Security

## Tools Used
1. **Wazuh**: For monitoring endpoint activities and detecting suspicious behavior.
2. **ClamAV**: To scan and remove malware from devices.
3. **MFA (Google Authenticator)**: For securing logins with multi-factor authentication.

## Implementation Steps
1. **Install Wazuh**:
   - Set up the Wazuh server and agent using [Wazuh Documentation](https://documentation.wazuh.com/).
   - Monitor file changes and log endpoint activity.
2. **Set Up ClamAV**:
   - Install ClamAV and configure regular scans:
     ```bash
     sudo apt install clamav
     freshclam
     clamscan -r /home
     ```
3. **Enable MFA**:
   - Install Google Authenticator and enable MFA for remote logins:
     ```bash
     sudo apt install libpam-google-authenticator
     google-authenticator
     ```

## Testing
- Simulate phishing attacks and malware infections, then check detection logs in Wazuh and ClamAV.
