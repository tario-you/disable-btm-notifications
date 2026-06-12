# Disable macOS System Nuisance Notifications

Small macOS configuration profile that suppresses a few noisy system notification families:

- "Background Items Added" / "Login Items"
- Time Machine "No Backups" reminders

The profile targets these notification identifiers:

- `com.apple.BTMNotificationAgent`
- `com.apple.btmnotificationagent`
- `_system_center_:com.apple.tmhelperagent`
- `com.apple.timemachine.HelperAgent`
- `com.apple.TMHelperAgent`
- `com.apple.backup.launcher`

It does not disable, unload, or remove any background items or Time Machine services. It only disables the notification surfaces.

## Install

Open `Disable-Background-Items-Added-Notifications.mobileconfig`, then approve it in:

```text
System Settings > General > Device Management
```

## Remove

Open:

```text
System Settings > General > Device Management
```

Select `Disable macOS System Nuisance Notifications`, then remove the profile.

## Audit Background Items

You can still review background items in:

```text
System Settings > General > Login Items & Extensions
```
