# Disable Background Items Added Notifications

Small macOS configuration profile that suppresses the system "Background Items Added" / "Login Items" notification family.

The profile targets the macOS Background Task Management notification agent:

- `com.apple.BTMNotificationAgent`
- `com.apple.btmnotificationagent`

It does not disable, unload, or remove any background items. It only disables the notification surface that announces newly registered login/background items.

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

Select `Disable Background Items Added Notifications`, then remove the profile.

## Audit Background Items

You can still review background items in:

```text
System Settings > General > Login Items & Extensions
```
