<p align="center">
<img src="https://raw.githubusercontent.com/khoa083/khoa/main/Khoa_ne/img/Rainbow.gif" width="60%"/>
</p>

<div align="center">

<p align="center">
<img src="https://api.visitorbadge.io/api/visitors?path=priyanshu-singh/C_OS_Windows_Automation&label=Project%20views&countColor=%23263759&style=flat-square&labelStyle=none"/>
</p>

<img src="https://raw.githubusercontent.com/khoa083/khoa/main/Khoa_ne/img/Rainbow.gif" width="60%"/>

<br/>

# Windows System Automation & Control Using C

**Low-level Windows automation toolkit for system administration and control**

</div>

---

## 📋 Overview

This project is a **comprehensive Windows system automation suite** built entirely in **C programming language**. It provides low-level control over Windows operating system functionalities through command-line utilities, enabling automated system management, hotspot control, power operations, and device manipulation — all with minimal user interaction and maximum efficiency.

The toolkit leverages Windows system commands and APIs to create powerful automation tools that can streamline repetitive tasks and provide quick access to system controls that would otherwise require multiple clicks through the Windows interface.

---

## ✨ Core Capabilities

### 🌐 **Hotspot Management**
- Enable/disable Windows Mobile Hotspot
- Configure hosted network settings
- View hotspot status and connected devices
- Automatic Wi-Fi sharing configuration
- Administrator-level network control

### ⚡ **Power Control Suite**
- Shutdown system with custom delays
- Restart computer instantly
- Lock workstation
- Sleep/Hibernate mode
- User logout functionality

### 📊 **System Information Access**
- Complete system information (msinfo32)
- Device driver management
- IP configuration (ipconfig)
- Comprehensive system details (systeminfo)
- Hardware and software inventory

### 🖥️ **Display Management**
- Screen projection modes (duplicate/extend)
- Display resolution configuration
- Internal display only mode
- Multi-monitor setup control

### 🛠️ **System Utilities**
- Virtual keyboard launcher
- Program installation/uninstallation manager
- Power plan configuration
- Network adapter settings
- Volume and device controls

---

## 🎯 Features Breakdown

### Hotspot Configuration Tool (`Hotspot.c`)

**Main Features:**
1. **Allow and Start Hotspot** - Initializes and starts Windows hosted network
2. **Stop and Disallow Hotspot** - Safely disables hosted network
3. **Show Hotspot Information** - Displays current hotspot status and settings
4. **Open WiFi Configuration** - Quick access to network adapter settings
5. **Change Hibernation Settings** - Configure when laptop enters sleep mode

**Technical Implementation:**
- Uses `netsh wlan` commands for network management
- Opens `ncpa.cpl` for network connection settings
- Provides step-by-step instructions for network sharing
- Includes user-friendly console interface with color coding

### System Tools Suite (`Tools_in_System.c`)

**Power Management:**
- Immediate shutdown (`SHUTDOWN -s -t 0`)
- System restart (`SHUTDOWN -r -t 0`)
- Workstation lock (`rundll32.exe user32.dll,LockWorkStation`)
- Sleep mode (`SHUTDOWN -h`)
- User logout (`SHUTDOWN -l`)

**Information Retrieval:**
- System Information (`msinfo32`)
- Device Drivers (`devmgmt.msc`)
- Network Configuration (`ipconfig`)
- Complete System Details (`systeminfo`)
- Installed Programs (`control appwiz.cpl`)

**Display Controls:**
- Clone displays (`displayswitch /clone`)
- Internal display only (`displayswitch /internal`)
- Resolution settings (`desk.cpl`)
- Virtual keyboard (`osk.exe`)

---

## 🏗️ Project Structure

```
C_OS_Windows_Automation/
│
├── 📁 Screenshot/              # Screenshot automation tools
│   └── [Screenshot utilities and executables]
│
├── 📁 Shortcuts/               # Windows shortcut creation & management
│   └── [Shortcut generation programs]
│
├── 📁 Manipulation/            # System control utilities
│   ├── Hotspot.c              # Wi-Fi hotspot management
│   ├── Tools_in_System.c      # Power and system tools
│   └── [Compiled executables]
│
├── 📄 LICENSE                  # Apache 2.0 License
└── 📄 README.md                # This file
```

---

## 🚀 Getting Started

### Prerequisites

**Required Software:**
- **GCC Compiler** or **MinGW** (for Windows)
- **Windows OS** (Windows 8.1 or later recommended)
- **Administrator privileges** (for network and system operations)

**Required Utilities:**
- **nircmd.exe** - Extended Windows command-line utility
  - Download from: https://www.nirsoft.net/utils/nircmd.html
  - Add to system PATH for global access

### Installation & Setup

#### 1. **Clone the Repository**
```bash
git clone <repository-url>
cd C_OS_Windows_Automation
```

#### 2. **Install nircmd.exe**
```bash
# Download nircmd.exe
# Extract to a permanent location (e.g., C:\Tools\nircmd)
# Add to PATH environment variable
```

**Adding nircmd to PATH:**
1. Right-click "This PC" → Properties
2. Advanced System Settings → Environment Variables
3. Edit "Path" variable
4. Add nircmd.exe directory location
5. Click OK to save

#### 3. **Compile C Programs**

**Using GCC/MinGW:**
```bash
# Compile Hotspot Manager
gcc Hotspot.c -o Hotspot.exe

# Compile System Tools
gcc Tools_in_System.c -o Tools_in_System.exe
```

**Using Visual Studio:**
```bash
cl Hotspot.c /Fe:Hotspot.exe
cl Tools_in_System.c /Fe:Tools_in_System.exe
```

#### 4. **Run with Administrator Rights**

**For Hotspot functionality:**
1. Right-click `Hotspot.exe`
2. Select "Run as Administrator"
3. Follow on-screen instructions

**For System Tools:**
1. Right-click `Tools_in_System.exe`
2. Select "Run as Administrator"
3. Select desired operation from menu

---

## 💻 Usage Guide

### Hotspot Manager

```
***********************************************
 Hotspot Configuration:

   1. Allow and Start Hotspot ...
   2. Stop and disallow Hotspot...
   3. Show Hotspot Informations...
   4. Open Wifi Configuration...
   5. Change when laptop hibernate...

   0. Exit...
***********************************************
  Choose a number :
  -->
```

**Step-by-step Hotspot Setup:**
1. Run `Hotspot.exe` as Administrator
2. Select option `1` to enable and start hotspot
3. When `ncpa.cpl` opens, right-click your Wi-Fi adapter
4. Go to Properties → Sharing tab
5. Enable "Allow other network users to connect"
6. Select your hotspot from dropdown
7. Click OK
8. Hotspot is now active!

### System Tools Suite

```
***************************************
 Power Tools :

   1. Shutdown computer...
   2. Restart...
   3. Lock workstation...
   4. Sleep mode...
   5. Logout (optional)

 Informations :

   6. System Information...
   7. Device Drivers...
   8. Hotspot Management...
   [... more options ...]
***************************************
```

---

## 🎨 Customization

### Creating Shortcuts

**For Quick Access:**
1. Right-click on any `.exe` file
2. Select "Create Shortcut"
3. Right-click the shortcut → Properties
4. Click "Change Icon" to customize
5. Pin to Taskbar for instant access

**Recommended Shortcuts:**
- Hotspot.exe → Pin to Taskbar
- Tools_in_System.exe → Desktop shortcut
- Frequently used tools → Start Menu

### Console Appearance

Both programs use custom console styling:
- **Color:** Light blue text on white background (`system("color f9")`)
- **Window Size:** 50 columns (adjustable in code)
- **Clear screen** after each operation for clean interface

**To customize colors:**
```c
// In the main() function, modify:
system("color XY");
// X = background color
// Y = text color
// Example: "color 0A" = black background, green text
```

---

## 🔧 Technical Details

### Windows System Commands Used

| Command | Purpose |
|---------|---------|
| `netsh wlan set hostednetwork` | Configure Wi-Fi hotspot |
| `netsh wlan start/stop hostednetwork` | Control hotspot state |
| `SHUTDOWN -s/-r/-h/-l` | Power management operations |
| `rundll32.exe user32.dll,LockWorkStation` | Lock screen |
| `msinfo32` | Open System Information |
| `devmgmt.msc` | Device Manager |
| `ipconfig` | Network configuration |
| `systeminfo` | Detailed system info |
| `ncpa.cpl` | Network connections |
| `displayswitch /clone` | Display projection |

### Programming Concepts

- **Process Management:** Using `process.h` for system execution
- **Standard I/O:** `stdio.h` for user interaction
- **String Handling:** `string.h` for text operations
- **System Calls:** Direct Windows command execution
- **Menu-driven Interface:** Switch-case control flow
- **Loop Control:** Do-while loops for continuous operation

---

## ⚠️ Important Notes

### Security & Permissions

1. **Administrator Rights Required:**
   - Hotspot management requires admin privileges
   - Some system operations need elevated permissions
   - Always right-click → "Run as Administrator"

2. **Firewall Considerations:**
   - Windows Firewall may prompt for network access
   - Allow access for hosted network functionality
   - Configure firewall rules if issues persist

3. **Network Sharing:**
   - Only one network adapter can be shared at a time
   - Disable other sharing before enabling hotspot
   - Check adapter compatibility for hosted network support

### Compatibility

**Tested On:**
- ✅ Windows 10 (all versions)
- ✅ Windows 8.1
- ✅ Windows 11
- ⚠️ Windows 7 (limited hotspot support)

**Hardware Requirements:**
- Wi-Fi adapter with hosted network support
- Minimum 2GB RAM
- Administrator account access

---

## 🐛 Troubleshooting

### Common Issues

**Hotspot won't start:**
```bash
# Check if hosted network is supported
netsh wlan show drivers

# Look for "Hosted network supported : Yes"
# If "No", your adapter doesn't support this feature
```

**Network sharing not available:**
- Ensure you're running as Administrator
- Disable any VPN connections
- Check Windows Firewall settings
- Verify Wi-Fi adapter is enabled

**Commands not recognized:**
- Verify nircmd.exe is in PATH
- Restart terminal/PowerShell after PATH changes
- Check for typos in command syntax

---

## 📚 Learning Resources

### Topics Covered in This Project

- ✅ C Programming fundamentals
- ✅ Windows system administration
- ✅ Network configuration and management
- ✅ System calls and process management
- ✅ Command-line interface design
- ✅ Menu-driven applications
- ✅ Device and resource control

### Useful Commands Reference

```bash
# Network Management
netsh wlan show hostednetwork          # Show hotspot status
netsh wlan show drivers                # Check adapter capabilities
ipconfig /all                          # Full network configuration

# System Information
systeminfo | more                      # Paginated system info
wmic cpu get name                      # CPU information
wmic os get caption,version            # OS details

# Power Management
powercfg /list                         # List power plans
powercfg /energy                       # Generate energy report
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Ways to Contribute

1. **Bug Reports:** Found a bug? Open an issue
2. **Feature Requests:** Have an idea? Share it!
3. **Code Improvements:** Submit a pull request
4. **Documentation:** Help improve the README
5. **Testing:** Test on different Windows versions

### Contribution Guidelines

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **Apache License 2.0**.

You are free to:
- ✅ Use commercially
- ✅ Modify the code
- ✅ Distribute
- ✅ Sublicense
- ✅ Use patents

See the [LICENSE](LICENSE) file for complete details.

---

## 👤 Author & Contact

<div align="center">

**Priyanshu Singh**

[![Phone](https://img.shields.io/badge/Phone-%2B1%20617%20937%209810-blue?style=for-the-badge&logo=phone)](tel:+16179379810)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github)](https://github.com/priyanshu-singh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/priyanshu-singh)

**📞 Contact:** +1 617 937 9810

</div>

### Get in Touch

- 💬 Questions? Open an issue
- 🐛 Found a bug? Report it
- 💡 Have suggestions? Let me know
- 🤝 Want to collaborate? Reach out!

---

## 🙏 Acknowledgments

- **Microsoft Windows** - For the robust OS platform
- **NirSoft** - For the excellent nircmd utility
- **MinGW Project** - For GCC compiler on Windows
- **Open Source Community** - For continuous inspiration
- **Stack Overflow** - For problem-solving assistance

---

## 📈 Future Enhancements

**Planned Features:**
- 🔄 Automatic hotspot reconnection
- 📊 Network usage statistics
- 🔐 Enhanced security options
- 🎨 GUI version using Windows API
- 📱 Mobile app companion
- ⏰ Scheduled task automation
- 📝 Log file generation
- 🌍 Multi-language support

---

<div align="center">

---

### 𝚂𝚑𝚘𝚠 𝚜𝚘𝚖𝚎 💙 𝚋𝚢 𝚜𝚝𝚊𝚛𝚛𝚒𝚗𝚐 ⭐ 𝚝𝚑𝚎 𝚛𝚎𝚙𝚘𝚜𝚒𝚝𝚘𝚛𝚢!

---

**Made with ❤️ by Priyanshu Singh**

© 2026 Priyanshu Singh. All rights reserved.

<img src="https://raw.githubusercontent.com/khoa083/khoa/main/Khoa_ne/img/Rainbow.gif" width="60%"/>

[Back to Top](#windows-system-automation--control-using-c) ⬆️

</div>
