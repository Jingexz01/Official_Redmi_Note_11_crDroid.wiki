## 📲 Installation Guide – crDroid 11.6 for Redmi Note 11 (spes)
````markdown


🛠️ Build Info
 
> Build Type: Monthly 
> crDroid Version: 11.6  
> Device: Xiaomi Redmi Note 11 (spes)  
> Maintainer: Jingexz01  
> Build Date: 2025-06-28  


⚠️ Disclaimer
  
> Flash at your own risk.  
> I am not responsible for bricked devices, data loss, or any damage caused.


✅ Requirements

- Unlocked bootloader
- Working USB connection + ADB/Fastboot
- Compatible recovery (recommended: crDroid Recovery)
- Clean data wipe (format `data`)
- Basic flashing knowledge
````
---

## 🧰 Flashing Instructions


### Step 1: Flash Recovery
Boot into **Fastboot Mode** (`Power + Volume Down`) and flash crDroid Recovery:

```
fastboot flash recovery crdroid-recovery-spes.img
fastboot reboot recovery
```

---

### Step 2: Wipe Data

In recovery:

```
Factory reset → Format data/Factory Reset → Tap "yes"
```

---

### Step 3: Flash ROM

* Copy the ROM `.zip` to internal storage (or use sideload)
* In crDroid Recovery:

  * `Apply update`
  * In your computer either cmd or terminal do **adb sideload filename.zip** Example: adb sideload crdroid11.6-spes.zip
  * Click enter and wait for flash to finish.

---

### Step 4: Flash GApps (Optional)

* Only if you want to use Google Apps
* Flash GApps `.zip` immediately **after ROM**, without reboot. But when asked to reboot to recovery then you can, after that you can click `Apply update` and proceed with `adb sideload gapps.zip` depending on what the filename of your gapps zip file is.

---

### Step 5: Reboot

* Go back to main menu
* Select `Reboot → System`

*First boot will take a few minutes.*

---

## 📁 Downloads

| File                    | Link                                                                 |
|-------------------------|----------------------------------------------------------------------|
| 🔗 crDroid ROM Zip       | [Download crDroid-11.0-20250624-spes-UNOFFICIAL.zip](https://github.com/Jingexz01/Unoffical_Redmi_Note_11_crDroid/releases) |
| 🧩 Recovery (Optional)   | [crDroid Recovery – spes](https://github.com/Jingexz01/Unoffical_Redmi_Note_11_crDroid/releases) |
| 🅶 GApps (Optional)       | [NikGApps](https://sourceforge.net/projects/nikgapps/files/Releases/Android-15/11-Jun-2025/) |

## NikGapps Variants (Android 15 - arm64 - 2025-06-11)

---

1. **NikGapps-go-arm64-15-20250611-signed.zip**

* **Size:** 188.5 MB
* **Type:** Minimal for low-end devices
* **Description:**

  * Designed for Android Go or low-RAM devices.
  * Includes only essential Google apps and services for functionality.
  * Focuses on speed and lightness — ideal for performance-limited devices.
  * Usually includes: Play Store, Google Play Services, Setup Wizard.

---

2. **NikGapps-full-arm64-15-20250611-signed.zip**

* **Size:** 1.1 GB
* **Type:** Complete experience
* **Description:**

  * Includes every Google app and service found on Pixel devices.
  * Ideal for users wanting the full suite of Google functionality out-of-the-box.
  * Includes: Gmail, Maps, Google Photos, Google Assistant, Digital Wellbeing, Google Dialer, etc.
  * Heaviest package—may slow down devices with limited resources.

---

3. **NikGapps-stock-arm64-15-20250611-signed.zip**

* **Size:** 923.3 MB
* **Type:** Typical stock experience
* **Description:**

  * Mimics a standard Pixel phone experience.
  * Balanced between full and basic—includes popular Google apps.
  * May include: Gmail, Google Maps, Google Calendar, YouTube, Assistant.
  * Doesn’t include every single app like the full variant.

---

4. **NikGapps-omni-arm64-15-20250611-signed.zip**

* **Size:** 523.7 MB
* **Type:** Customizable & modular
* **Description:**

  * Meant for advanced users who want to tweak everything.
  * Includes apps in a modular format so you can selectively install or remove them post-flash.
  * A mix of functionality with room for personalization.
  * Sits between stock and basic in terms of included content.

---

5. **NikGapps-basic-arm64-15-20250611-signed.zip**

* **Size:** 243.9 MB
* **Type:** Essential plus some extras
* **Description:**

  * Includes core apps plus some extras like YouTube, Gmail, and Maps.
  * Suitable if you want Google services and a few commonly used apps without going full-stock.
  * Lighter than stock but more functional than core.

---

6. **NikGapps-core-arm64-15-20250611-signed.zip**

* **Size:** 126.2 MB
* **Type:** Minimal / Bare-bones
* **Description:**

  * Includes only Google Play Services, Play Store, and Setup Wizard.
  * Meant for users who want to add apps manually later via Play Store.
  * Best choice for performance-oriented users or those wanting custom app control.

---

## 🙋 Support

Need help? Open an issue on github.