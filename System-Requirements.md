# System Requirements

## Minimum Requirements

| Component | Requirement |
|-----------|------------|
| **Operating System** | Windows 11 (64-bit) |
| **RAM** | 8 GB minimum |
| **Processor** | Intel Core i5 or equivalent |
| **Storage** | 200 MB free space |
| **Display** | 1920x1080 recommended |
| **Network** | Required for license validation and Google Sheets |

---

## Recommended Configuration

| Component | Recommendation |
|-----------|---------------|
| **Operating System** | Windows 11 Pro (latest updates) |
| **RAM** | 16 GB or more |
| **Processor** | Intel Core i7 or better |
| **Storage** | SSD with 500 MB free space |
| **Display** | Dual monitor setup (one for admin, one for timer display) |
| **Network** | Stable internet connection (10+ Mbps) |

---

## Tested Configuration

TimeCast Pro has been thoroughly tested on:
- **OS**: Windows 11 Pro
- **CPU**: Intel Core i7-9750H
- **RAM**: 16 GB DDR4
- **Storage**: NVMe SSD
- **Network**: Gigabit Ethernet

---

## Important Notes

### Windows 10 Compatibility
Windows 10 **may work** but is not officially supported. Some features might behave differently or have reduced performance.

### Memory Requirements
⚠️ **Critical**: TimeCast Pro requires minimum **8 GB RAM**. The application may crash or become unstable on systems with 4 GB RAM or less.

### Internet Connection
Internet is required for:
- Initial license validation
- Trial period verification
- Google Sheets integration
- Automatic update checks
- AI-powered company name normalization

Offline operation is possible after initial activation, but some features will be limited.

### Multiple Monitors
For best experience:
- **Monitor 1**: Admin interface (control panel)
- **Monitor 2**: Timer display (HDMI output for presentation)

TimeCast Pro supports multi-monitor setups and can remember window positions.

---

## Software Dependencies

TimeCast Pro is a **portable application** - no installation required!

Included in the package:
- Node.js runtime (embedded)
- Electron framework
- All required libraries

No additional software installation needed.

---

## Network Requirements

### Firewall Configuration
TimeCast Pro may need firewall exceptions for:
- **Port 3000** - Default web server port
- **Port 8088** - vMix API (if using vMix integration)
- **Port 55443** - Yeelight bulb discovery

### vMix Integration
- vMix must be running on the same network
- API access must be enabled in vMix settings
- Firewall must allow connection to vMix port

### Google Sheets
- Outbound HTTPS (port 443)
- Access to docs.google.com
- Sheet must have "Anyone with the link can view" permission

---

## Performance Optimization

### V8 Cache
TimeCast Pro uses **v8CacheOptions: 'code'** for faster startup:
- ~15-20% improvement in load time
- Creates "Code Cache" folder (~100KB)
- Safe to delete if needed

### Best Practices
1. Close unnecessary applications
2. Ensure adequate free RAM
3. Use SSD for installation
4. Keep Windows updated
5. Disable antivirus scanning for TimeCast folder (if needed)

---

## Troubleshooting

### Application Won't Start
- Verify 8 GB RAM minimum
- Check Windows version (11 required)
- Try running as Administrator
- Check antivirus isn't blocking

### Slow Performance
- Ensure SSD is not full
- Close other memory-intensive apps
- Check for Windows updates
- Restart computer

### Network Issues
- Verify internet connection
- Check firewall settings
- Ensure required ports are open
- Test with different network

---

## Virtual Machine Support

TimeCast Pro can run in virtual machines with:
- Adequate resource allocation (8+ GB RAM to VM)
- Hardware acceleration enabled
- Network bridging configured
- USB passthrough for Stream Deck (if needed)

**Note**: Performance may be reduced in VM environments.

---

For installation instructions, see [Installation](Installation).
