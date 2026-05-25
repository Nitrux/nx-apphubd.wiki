# Overview

This FAQ covers naming, usage quirks, and common points of confusion. 

## 1. What is NX AppHub Daemon?

NX AppHub Daemon is a background service that monitors new or removed AppBoxes in the system and integrates them with the desktop—including `.desktop` files, icons, and file associations—without requiring root access.

In daemon documentation, "AppBox" refers to managed bundles produced from curated YAML definitions that follow the AppBox policy in NX AppHub/NX AppHub Apps (Nitrux baseline alignment, trusted repository policy, and curated sandbox/runtime rules).

This wording follows the canonical AppBox definition in [NX AppHub FAQ → 1. Why are the files called AppBoxes?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#1-why-are-the-files-called-appboxes).

## 2. Will the NX AppHub Daemon integrate AppImages?

Supported behavior is AppBox integration, not generic AppImage integration.

If an AppImage is renamed to match the AppBox filename pattern and placed in the `~/.local/bin/nx-apphub/` directory, the daemon may still integrate it, but this is unsupported behavior.

This edge case bypasses AppBox validation. Future daemon versions may enforce stricter checks, so you should not rely on this behavior.

## 3. How does NX AppHub Daemon differ from appimaged?

Unlike `appimaged`, which attempts to integrate any AppImage automatically, the NX AppHub Daemon handles files placed in a dedicated directory. 

This focus avoids unexpected behavior, edge cases, and integration errors.

NX AppHub Daemon also does not require a service to start it; it is a lightweight daemon designed to run silently in the background.

For example, to clarify how they differ, here's a side-by-side comparison:

| Feature | appimaged | NX AppHub Daemon |
|:--------|:----------|:-----------|
| Integration Scope     | Integrates any AppImage automatically, regardless of type                                              | Supported scope: AppBoxes in a specific directory. Renamed arbitrary AppImages may be picked up as unsupported edge cases |
| GUI vs CLI Detection  | No distinction—all integrated into the application menu                                                | Distinguishes between GUI and CLI applications as declared in the app's YAML definition|
| CLI Applications      | Added to the application menu like GUI apps, which can confuse when the AppImage "doesn't work" if launched from the application menu | Hidden from the menu if `NoDisplay=true` is set; instead, a ZSH alias is created; CLI apps work as native commands in a shell |
| GUI Applications      | Integrated into the application menu (launcher and icon)                                               | Integrated into the application menu (launcher and icon) if `NoDisplay=true` is absent |
| Sandboxing            | Modifies desktop launcher to launch the AppImage using Firejail                                        | NX AppHub Daemon does not handle sandboxing; Users can declaratively sandbox AppBoxes at build time in their YAML, optional for personal use but required for [NX AppHub Apps](https://github.com/Nitrux/nx-apphub-apps)|
            
This approach ensures CLI utilities behave like native shell commands, while only GUI applications appear in the menu, keeping the desktop environment clean, consistent, and user-friendly.

## 4. What files does NX AppHub Daemon generate?

It creates `.desktop` launchers and icon symlinks (or copies) under:

```
~/.local/share/applications/
~/.local/share/icons/
```

## 5. Will NX AppHub Daemon support custom AppImages in the future?

No. The daemon is intentionally minimal and designed to exhibit predictable behavior. Supporting arbitrary AppImage files introduces inconsistency.

## 6. Where does the NX AppHub Daemon look for AppBoxes?

It watches:

```
~/.local/bin/nx-apphub/
```

Files in this directory are processed. Files elsewhere, or with different extensions, are ignored.

## 7. Can I disable the NX AppHub Daemon?

Yes. While it runs automatically in Nitrux, users can deactivate it like any user-level background service. However, doing so will prevent AppBoxes from being automatically integrated.

## 8. Does NX AppHub Daemon manage AppBox removal?

Yes. NX AppHub Daemon will automatically remove the associated desktop launcher and icon when deleting an AppBox.

## 9. Is NX AppHub Daemon extensible?

No. It is intentionally kept minimal. No plugin system and user-configurable extensions exist. It assumes that all AppBox files follow a consistent structure.

## 10. How is NX AppHub Daemon different from appimaged in terms of sandboxing?

Unlike `appimaged`, which only launches AppImages in a Firejail sandbox when Firejail is available, NX AppHub Daemon does not rely on external heuristics to determine whether to sandbox the application.

Instead, AppBoxes define how they should be launched, including support for sandboxing with Firejail, AppArmor, Bubblewrap, or a combination of these, as specified in their YAML definitions; this provides explicit control over sandboxing at build time.
