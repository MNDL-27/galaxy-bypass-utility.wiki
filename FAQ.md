# Frequently Asked Questions (FAQ)

## 🔋 Power Bypass Questions

### Does Power Bypass work with wireless charging?
**No**, Power Bypass only works with **wired USB-PD charging (20W+)**. Wireless charging will not activate the Power Bypass feature.

### My charger is 25W but Power Bypass isn't working. Why?
Check these requirements:
- Must be **USB-PD (Power Delivery) compatible**
- Cable must support the full wattage  
- Some chargers need specific cables (e.g., USB-C to USB-C)
- Try a different USB-C cable
- Check if your charger supports Samsung's fast charging protocols

### Does Power Bypass work with all chargers?
No, requirements are:
- **20W minimum output**
- **USB-PD (Power Delivery) protocol support**
- **Compatible cable** (usually USB-C to USB-C)
- **Wired connection** (no wireless)

## 📱 Device Compatibility

### Which Samsung devices are supported?
**Confirmed Working:**
- **Galaxy S20, S21, S22, S23, S24** (all variants)
- **Galaxy Note 20** series  
- **Galaxy Z Fold/Flip** series (with GOS)

**Not Supported:**
- Galaxy A series (most models lack GOS)
- Galaxy M series
- Pre-2020 devices

**Detection Method**: Go to Settings → Advanced features → Game Launcher. If it exists, your device likely supports this tool.

### Why doesn't my Galaxy A54 work?
Most Galaxy A-series devices don't have **GOS (Game Optimization Service)**, which is required for this tool to function. Samsung typically reserves GOS for flagship devices.

## 🔥 Safety & Overheating

### Will disabling GOS make my phone overheat?
**Potentially yes**. GOS exists to prevent overheating by limiting performance. When disabled:
- Monitor your device temperature closely
- Take breaks during long gaming sessions
- Use Power Bypass (with 20W+ charger) to reduce heat
- Stop gaming if the device gets too hot

### Is this safe? Will it void my warranty?
The tool is relatively safe because:
- ✅ Uses official ADB commands (no root)
- ✅ All changes are reversible
- ✅ No system files are modified
- ✅ Open source and transparent

**Warranty**: Technically, any modification could affect warranty, but these are software settings changes that can be completely reversed.

## 🎮 Gaming Performance

### Which games benefit most from this?
High-performance games that are typically throttled:
- **Battle Royales**: PUBG Mobile, Fortnite, Call of Duty Mobile
- **Racing Games**: Asphalt 9, Real Racing 3
- **Graphics-Intensive**: Genshin Impact, Honkai Impact
- **Emulators**: GameCube, PS2, etc.

Casual games may not show noticeable improvements.

### How much performance improvement can I expect?
Results vary by device and game:
- **Frame rates**: Often 10-30% improvement in demanding games
- **Consistency**: More stable frame rates, less stuttering
- **Temperature**: Power Bypass can reduce heat by 5-10°C
- **Battery**: May drain faster due to higher performance

## 💻 Technical Questions

### Can I run this on Mac or Linux?
Currently **Windows only**. The batch script (.bat) is Windows-specific. However:
- The ADB commands work on any platform
- Someone could port this to shell scripts for Mac/Linux
- You can run the ADB commands manually on any OS

### Do I need to install ADB separately?
**No!** Galaxy Bypass Utility v2.0+ includes ADB Platform Tools. Just download, extract, and run.

### What ADB commands does this tool use?
Main commands:
```bash
# Enable Power Bypass
adb shell settings put system pass_through 1

# Disable GOS components
adb shell pm disable-user com.samsung.android.game.gos
adb shell pm disable-user com.samsung.android.game.gametools
adb shell pm disable-user com.samsung.android.game.gamehome
```

## 🔄 Usage & Recovery

### How do I completely reset everything?
To fully reset:
1. Run the tool and select **Option 2** (Restore Defaults)
2. Restart your phone
3. Alternatively: Settings → Apps → Game Launcher → Storage → Clear Data

This restores all game-related settings to factory defaults.

### The tool isn't detecting my phone. What should I do?
**Troubleshooting steps:**
1. Enable **USB Debugging** (Developer options)
2. **Authorize your PC** when prompted on phone
3. Try a **different USB cable**
4. Use a **different USB port**
5. **Restart both devices**
6. Run tool **as Administrator**

### Can I use this with other gaming optimization tools?
**Not recommended**. Using multiple optimization tools simultaneously can:
- Cause conflicts
- Lead to system instability  
- Make it difficult to troubleshoot issues

Choose one tool and use it consistently.

## 🛠️ Error Messages

### "ADB files not found" error
- Make sure you extracted **all files** including the `adb` folder
- Don't run from inside a zip file
- Check that `adb.exe` exists in the `adb` subfolder

### "Device unauthorized" error  
- Check your phone for USB debugging authorization prompt
- Make sure to check "Always allow from this computer"
- Try disconnecting and reconnecting the USB cable

### "No devices found" error
- Ensure USB debugging is enabled
- Try a different USB cable or port
- Restart ADB: Run tool as Administrator
- Check if your phone appears in Device Manager

---

**Still need help?** [Create an issue](https://github.com/MNDL-27/galaxy-bypass-utility/issues) or visit [protik.eu.org](https://protik.eu.org) for support!