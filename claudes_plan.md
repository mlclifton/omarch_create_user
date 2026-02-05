# Test User Management Script - Approach

## Current Environment Summary

**User Details:**
- Username: `mike`, UID: 1000, GID: 1000
- Groups: `mike`, `docker`, `input`, `wheel`
- Shell: `/usr/bin/bash`

**Desktop Stack:**
- **Compositor**: Hyprland (Wayland)
- **Display Manager**: SDDM with autologin
- **Session Manager**: UWSM (Universal Wayland Session Manager)
- **Config Framework**: Omarchy

**Key Config Locations:**
- `~/.config/hypr/` - Hyprland window manager config
- `~/.config/omarchy/` - Theme and desktop customizations
- `~/.local/share/omarchy/` - Omarchy defaults
- `~/.bashrc` - Shell config (sources Omarchy defaults)
- `~/.config/mimeapps.list` - Default applications
- `~/.config/user-dirs.dirs` - XDG directories

---

## Finalized Approach

Based on your choices:
- **Naming**: Sequential (`testuser1`, `testuser2`, etc.)
- **Groups**: All groups (`wheel`, `docker`, `input`)
- **Password**: Prompt each time
- **Configs**: Desktop essentials

### Script: `create-test-user`

A bash script with the following commands:

```
create-test-user create    # Create next sequential test user
create-test-user list      # List all test users
create-test-user delete N  # Delete testuser N
create-test-user switch N  # Switch to testuserN (fast user switch, no logout needed)
```

### What Gets Created

When creating a test user:

1. **User account**: `testuserN` with UID auto-assigned
2. **Groups**: `wheel`, `docker`, `input`
3. **Shell**: `/usr/bin/bash`
4. **Home directory**: `/home/testuserN`

### Configs Copied (Desktop Essentials)

From your home directory:
- `~/.config/hypr/` - Hyprland config (window manager)
- `~/.config/omarchy/` - Theme and desktop customizations
- `~/.local/share/omarchy/` - Omarchy defaults
- `~/.bashrc` - Shell configuration
- `~/.bash_profile` - Bash profile
- `~/.config/mimeapps.list` - Default applications
- `~/.config/user-dirs.dirs` - XDG directories
- `~/.config/waybar/` - Status bar (if exists)
- `~/.config/mako/` - Notifications (if exists)

### Implementation Notes

1. Script requires `sudo` to run (checks at start)
2. Tracks created users in a state file (`~/.local/share/create-test-user/users.list`)
3. Copies configs with correct ownership
4. Password set via `passwd` command (interactive prompt)
5. Test users can log in via SDDM session picker

### File Structure

```
~/Projects/create_user/
├── create-test-user       # Main script
└── README.md              # Usage documentation (optional)
```

### How Login Works (Fast User Switching)

Similar to macOS, the script supports switching users **without logging out**:

```
create-test-user switch N   # Switch to testuserN (keeps your session running)
```

**How it works:**
1. Uses SDDM's D-Bus interface or `loginctl` to start a new session
2. Your current session stays running (locked)
3. SDDM greeter appears on a new virtual terminal
4. Test user logs in with their password
5. To switch back: lock the test session or use Ctrl+Alt+F1 (your original TTY)

**Implementation options (in order of preference):**
1. `loginctl lock-session` + SDDM greeter handles new login
2. Direct SDDM D-Bus call: `busctl call org.freedesktop.DisplayManager ...`
3. `chvt` to switch to greeter TTY if SDDM is configured for multi-session

Both sessions run simultaneously - you can switch between them using Ctrl+Alt+F1/F2 or by locking/switching from the desktop.
