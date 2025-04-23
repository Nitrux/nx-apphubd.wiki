# Overview

This FAQ digs into naming, usage quirks, and common confusion points. 

## 1. What is NX AppHub Daemon?

NX AppHub Daemon is a background service that watches for new or removed AppBoxes in the system and integrates them with the desktop—including `.desktop` files, icons, and file associations—without root access.

## 2. Will NX AppHub Daemon integrate other AppImages?

By design, it's not intended to integrate other Appimages than those existing as an AppBox.

If an external AppImage is renamed to match the AppBox format and placed in the `~/.local/bin/nx-apphub/` directory, the daemon may integrate it, but this is not supported behavior.

This is an edge case that bypasses AppBox validation. Future daemon versions may enforce stricter checks, so you should not rely on this behavior.

## 3. How does NX AppHub Daemon differ from appimaged?

Unlike `appimaged`, which tries to integrate any AppImage, NX AppHub Daemon only handles AppBox files placed in a specific directory; this avoids edge cases and integration errors.

NX AppHub Daemon does not require to be started by a service either.

## 4. What files does NX AppHub Daemon generate?

It creates `.desktop` launchers and icon symlinks (or copies) under:

```
~/.local/share/applications/
~/.local/share/icons/
```

## 5. Will NX AppHub Daemon support custom AppImages in the future?

No. The daemon is intentionally minimal and focused on predictable behavior by design. Supporting arbitrary AppImage files introduces inconsistency.

## 6. Where does NX AppHub Daemon look for AppBoxes?

It watches:

```
~/.local/bin/nx-apphub/
```

Only AppBox files in this directory are processed. Files elsewhere, or with different extensions, are ignored.

## 7. Can I disable NX AppHub Daemon?

Yes. While it runs automatically in Nitrux, users can deactivate it like any user-level background service. However, doing so will prevent the automatic integration of AppBoxes.

## 8. Does NX AppHub Daemon manage AppBox removal?

Yes. NX AppHub Daemon will automatically remove the associated desktop launcher and icon when deleting an AppBox.

## 9. Is NX AppHub Daemon extensible?

No. It is intentionally kept minimal. No plugin system and user-configurable extensions exist. It works based on the assumption that all AppBox files follow a consistent structure.

## 10. How is NX AppHub Daemon different from appimaged in terms of sandboxing?

Unlike `appimaged`, which only launches AppImages inside a Firejail sandbox if Firejail is available, NX AppHub Daemon does not rely on external heuristics to determine if it has to sandbox the application.

Instead, AppBoxes define how they should be launched, including support for sandboxing using Firejail, Firejail, and AppArmor or Bubblewrap, as specified in their YAML definitions; this provides explicit control over sandboxing at build time.
