# Nokia/Alcatel-Lucent Router Configuration Tool

A guide to unlock and configure Nokia/Alcatel-Lucent routers by modifying configuration files.

## ⚠️ Disclaimer

**Proceed at your own risk.** Improper configuration may brick your router. Ensure you have backups before proceeding.

---

## 🚀 Quick Start (Recommended Method)

### Prerequisites
- Python 3.x installed
- [Nokia-router-cfg-tool.py](https://github.com/username/repo) script
- Router access (default: `192.168.1.1`)

### Steps

1. **Export Configuration**
   - Navigate to `192.168.1.1` (credentials: `admin`/`admin`)
   - Go to `Maintenance → Backup and Restore → Export`
   - Save as `config.cfg`

2. **Decrypt Configuration**
   ```bash
   python nokia-router-cfg-tool.py -d OYdLWUVDdKQTPaCIeTqniA==
   ```

3. **Unpack to XML**
   ```bash
   python nokia-router-cfg-tool.py -u config.cfg
   ```

4. **Modify XML Configuration**
   - Open the generated `.xml` file
   - Search for `TelnetSshAccount` section
   - Update credentials:
     ```xml
     <TelnetSshAccount n="TelnetSshAccount" t="staticObject">
       <Enable rw="RW" t="boolean" v="True"></Enable>
       <UserName ml="64" rw="RW" t="string" v="ONTUSER"></UserName>
       <Password ml="64" rw="RW" t="string" v="your_password"></Password>
     </TelnetSshAccount>
     ```
   - Set `LimitAccount_ONTUSER` to `false` for busybox access:
     ```xml
     <LimitAccount_ONTUSER rw="RW" t="boolean" v="false"></LimitAccount_ONTUSER>
     ```

5. **Repack Configuration**
   ```bash
   python nokia-router-cfg-tool.py -ple config-XXXXXXX-XXXXXX.xml 0x4924ea42
   ```

6. **Import Configuration**
   - Go to `Maintenance → Backup and Restore → Import`
   - Upload the new `.cfg` file
   - Wait for automatic reboot

7. **Enable Telnet/SSH**
   - Navigate to `Security → Access Control`
   - Enable Telnet and SSH for LAN (and WAN if needed)

8. **Access via Telnet**
   ```bash
   telnet 192.168.1.1
   # Login with ONTUSER and your password
   ```

---

## 🔧 Advanced: Root Access Method

### Tools Required
- [MobaXterm](https://mobaxterm.mobatek.net) or any Telnet client

### Steps

1. **Connect via Telnet**
   ```bash
   telnet 192.168.1.1
   # Username: admin
   # Password: admin
   ```

2. **Escalate to Shell**
   ```bash
   enable
   shell
   # When prompted for password2, paste: '; /bin/sh; #
   ```

3. **Backup Current Settings** (Optional but recommended)
   ```bash
   cfgcli dump
   ritool dump
   ```
   Save output via `Terminal → Save Terminal Text`

4. **Unlock Router Settings**
   ```bash
   ritool set OperatorID ALCL
   ```

5. **Verify**
   - Refresh `192.168.1.1` in browser
   - All settings should now be unlocked

---

## 📋 Important Notes

- **For Airtel Fiber Users**: Keep the unlocked configuration as-is
- **For Other ISPs**: Perform a factory reset after unlocking
  - Post-reset IP: `192.168.1.254`
  - Credentials: `AdminGPON` / `ALC#FGU`

---

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| Cannot decrypt config | Verify encryption key matches your router model |
| Import fails | Ensure Telnet is enabled before importing |
| Lost access | Factory reset via hardware button (hold 10s) |

---

## 📚 Resources

- [Nokia Router Config Tool](https://github.com/thedroidgeek/repo)
- [MobaXterm Download](https://mobaxterm.mobatek.net)

---

## 🤝 Contributing

Tested successfully on multiple Nokia/Alcatel-Lucent router models. Feel free to submit issues or improvements.

---

## ⭐ Found this helpful?

If this tool helped you unlock your router, please give it a ⭐ star on GitHub!

---

**Status**: ✅ Tested and verified on 33+ devices
