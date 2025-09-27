# Troubleshooting Guide

## 🚨 Common Issues & Solutions

### ADB Connection Issues

#### "ADB files not found in the 'adb' folder"
**Cause**: Missing or incomplete extraction of the utility files.

**Solutions**:
1. **Re-download** the latest release from GitHub
2. **Extract all files** - don't run from inside zip
3. Verify `adb` folder contains:
   - `adb.exe`
   - `AdbWinApi.dll` 
   - `AdbWinUsbApi.dll`
   - `fastboot.exe`

#### "Device unauthorized" 
**Cause**: Phone hasn't authorized your PC for USB debugging.

**Solutions**:
1. Check your phone screen for **authorization prompt**
2. Check **"Always allow from this computer"** box
3. Tap **"Allow"**  
4. If no prompt appears:
   - Disable USB debugging
   - Re-enable USB debugging
   - Reconnect cable

#### "No devices found" / "Waiting for ADB device" hangs
**Cause**: Phone not properly connected or USB debugging disabled.

**Solutions**:
1. **Enable USB Debugging**:
   - Settings → About phone → Software information
   - Tap "Build number" 7 times
   - Settings → Developer options → USB debugging (ON)

2. **Try different connections**:
   - Different USB cable
   - Different USB port (prefer USB 3.0)
   - Direct connection (no hubs)

3. **Driver issues**:
   - Install Samsung USB drivers
   - Check Device Manager for unknown devices
   - Try Samsung Smart Switch (installs drivers)

#### "ERROR: Could not connect to device"
**Cause**: Connection lost during operation.

**Solutions**:
1. **Don't disconnect** cable during operation
2. **Disable power saving** on USB ports
3. **Use shorter, high-quality** USB cable
4. **Close other ADB applications** (Android Studio, etc.)

### Device Compatibility Issues  

#### Tool runs but nothing happens
**Cause**: Device doesn't support GOS or Power Bypass.

**Solutions**:
1. **Check device compatibility** in [Device Compatibility](Device-Compatibility) page
2. **Verify GOS presence**:
   - Settings → Advanced features → Game Launcher
   - If missing, device likely unsupported

3. **Check One UI version**:
   - Settings → About phone → Software information
   - One UI 3.0+ generally supports GOS

#### Power Bypass not working despite compatible device
**Cause**: Regional restrictions or charger incompatibility.

**Solutions**:
1. **Verify charger requirements**:
   - 20W+ output minimum
   - USB-PD (Power Delivery) support
   - Proper USB-C cable

2. **Check manual activation**:
   - Game Launcher → Settings → "Pause USB power delivery"
   - If option missing, region may not support it

3. **Test different chargers**:
   - Official Samsung 25W charger
   - Other brand USB-PD chargers
   - Different USB-C cables

### Performance Issues

#### No performance improvement after disabling GOS
**Possible causes & solutions**:

1. **Game not optimized for higher performance**:
   - Try demanding games (Genshin Impact, PUBG Mobile)
   - Check if game has internal frame rate limits

2. **Thermal throttling still active**:
   - Use Power Bypass to reduce heat
   - Game in cooler environment
   - Take breaks to let device cool

3. **Other limitations present**:
   - Battery saving mode enabled
   - Performance mode not set to High
   - Background apps consuming resources

#### Device overheating after disabling GOS
**Expected behavior** - GOS prevents overheating by limiting performance.

**Management strategies**:
1. **Monitor temperature closely**
2. **Use Power Bypass** (reduces heat generation)
3. **Lower graphics settings** in games
4. **Take regular breaks**
5. **Game in cooler environment**
6. **Remove phone case** during gaming

### Windows & System Issues

#### "Windows protected your PC" warning
**Cause**: Windows SmartScreen protecting against unsigned files.

**Solutions**:
1. Click **"More info"**
2. Click **"Run anyway"**
3. Alternative: Right-click → Properties → Unblock → Apply

#### Tool won't run / Permission denied
**Cause**: Insufficient permissions or antivirus interference.

**Solutions**:
1. **Run as Administrator**:
   - Right-click `Battery Bypass Tool.bat`
   - Select "Run as administrator"

2. **Antivirus exclusion**:
   - Add galaxy-bypass-utility folder to antivirus exclusions
   - Temporarily disable real-time protection for testing

3. **Windows Defender**:
   - Windows Security → Virus & threat protection
   - Add exclusion for the utility folder

## 🔧 Advanced Troubleshooting

### Manual ADB Commands
If the tool fails, try running commands manually:

```cmd
# Navigate to adb folder
cd "path\to\galaxy-bypass-utility\adb"

# Check device connection
adb devices

# Manual Power Bypass enable
adb shell settings put system pass_through 1

# Manual GOS disable  
adb shell pm disable-user com.samsung.android.game.gos
```

### Reset All Settings
Complete reset process:

```cmd
# Re-enable all components
adb shell pm enable com.samsung.android.game.gos
adb shell pm enable com.samsung.android.game.gametools  
adb shell pm enable com.samsung.android.game.gamehome

# Disable Power Bypass
adb shell settings put system pass_through 0

# Restart phone
adb reboot
```

### Check Current Status
Verify current configuration:

```cmd
# Check Power Bypass status
adb shell settings get system pass_through

# Check GOS status  
adb shell pm list packages -d | findstr game
```

## 📊 Diagnostic Information

When reporting issues, include:

### Device Information
- Exact Samsung model (e.g., SM-G991B)
- Android version and One UI version
- Region/carrier variant
- Kernel version

### System Information  
- Windows version (10/11, build number)
- Antivirus software in use
- Other ADB tools installed

### Error Details
- Exact error message text
- Steps that led to the error
- Screenshots if helpful

### Tool Information
- Galaxy Bypass Utility version
- Where you downloaded it from
- Hash/checksum of downloaded file

---

**Still having issues?** [Create a detailed bug report](https://github.com/MNDL-27/galaxy-bypass-utility/issues/new?template=bug_report.md) with the above information!