**WARNING:** This repository contains work-in-progress code that may never be finished. It is largely untested and has been generated with assistance from AI tools (Gemini CLI and Claude Code).

# create-test-user

A bash script to manage test user accounts on a Hyprland/Wayland Linux desktop. Test users are created with the same desktop environment configuration as the primary user, enabling quick testing of applications, configurations, or workflows in an isolated user context.

## Purpose

- Create temporary test user accounts that mirror the primary user's desktop setup
- Switch between users without logging out (fast user switching like macOS)
- Manage (list/delete) test users from a single tool
- Ensure test users have a fully functional Hyprland desktop with Omarchy theming

## Requirements

- Arch Linux (or similar) with systemd
- Hyprland compositor with UWSM session manager
- SDDM display manager
- Omarchy desktop configuration framework
- sudo/root access

## Usage

```bash
create-test-user <command> [arguments]
```

### Commands

| Command | Description |
|---------|-------------|
| `create` | Create the next sequential test user (testuser1, testuser2, etc.) |
| `list` | List all test users created by this script |
| `delete <N>` | Delete testuserN and their home directory |
| `switch <N>` | Fast-switch to testuserN without logging out |

### Examples

```bash
# Create a new test user (prompts for password)
sudo create-test-user create

# List all test users
create-test-user list

# Switch to testuser1 (keeps current session running)
create-test-user switch 1

# Delete testuser2
sudo create-test-user delete 2
```

## How It Works

### User Creation (`create`)

1. **Determine next username**: Read state file to find the next sequential number
2. **Create system user**:
   ```bash
   useradd -m -s /usr/bin/bash -G wheel,docker,input testuserN
   ```
3. **Set password**: Interactive prompt via `passwd testuserN`
4. **Copy desktop configs**: Replicate essential configs to new user's home
5. **Fix ownership**: `chown -R testuserN:testuserN /home/testuserN`
6. **Update state file**: Record the new user

### Configuration Copying

The following are copied from the source user (template) to the test user:

| Source | Destination | Purpose |
|--------|-------------|---------|
| `~/.config/hypr/` | `/home/testuserN/.config/hypr/` | Hyprland window manager |
| `~/.config/omarchy/` | `/home/testuserN/.config/omarchy/` | Theme and customizations |
| `~/.local/share/omarchy/` | `/home/testuserN/.local/share/omarchy/` | Omarchy defaults (excludes .git) |
| `~/.config/omarchy.ttf` | `/home/testuserN/.config/omarchy.ttf` | Omarchy icon font |
| `~/.config/uwsm/` | `/home/testuserN/.config/uwsm/` | UWSM session manager (PATH, env vars) |
| `~/.bashrc` | `/home/testuserN/.bashrc` | Shell configuration |
| `~/.bash_profile` | `/home/testuserN/.bash_profile` | Bash profile |
| `~/.config/mimeapps.list` | `/home/testuserN/.config/mimeapps.list` | Default applications |
| `~/.config/user-dirs.dirs` | `/home/testuserN/.config/user-dirs.dirs` | XDG directories |
| `~/.config/environment.d/` | `/home/testuserN/.config/environment.d/` | systemd user environment (if exists) |
| `~/.config/autostart/` | `/home/testuserN/.config/autostart/` | XDG autostart applications (if exists) |
| `~/.config/waybar/` | `/home/testuserN/.config/waybar/` | Status bar (if exists) |
| `~/.config/mako/` | `/home/testuserN/.config/mako/` | Notifications (if exists) |
| `~/.config/ghostty/` | `/home/testuserN/.config/ghostty/` | Terminal emulator (if exists) |
| `~/.config/walker/` | `/home/testuserN/.config/walker/` | Application launcher (if exists) |
| `~/.config/fontconfig/` | `/home/testuserN/.config/fontconfig/` | Font configuration (if exists) |

### Fast User Switching (`switch`)

Enables switching to a test user without logging out of the current session:

1. **Lock current session**: `loginctl lock-session`
2. **Trigger SDDM greeter**: The lock causes SDDM to show the login screen
3. **User logs into test account**: SDDM starts a new session on a different VT
4. **Both sessions coexist**: Original session on VT1, test session on VT2

**Switching back:**
- Lock the test session (triggers greeter, log back into main user)
- Or use `Ctrl+Alt+F1` to jump directly to the original session's VT

**Alternative implementation** (if lock-based approach doesn't work):
```bash
# Direct D-Bus call to SDDM
busctl call org.freedesktop.DisplayManager /org/freedesktop/DisplayManager/Seat0 \
    org.freedesktop.DisplayManager.Seat SwitchToGreeter
```

### User Listing (`list`)

1. Read state file at `~/.local/share/create-test-user/users.list`
2. Verify each user still exists via `id testuserN`
3. Display active test users with their creation date

### User Deletion (`delete`)

1. **Kill user processes**: `loginctl terminate-user testuserN`
2. **Remove user and home**: `userdel -r testuserN`
3. **Update state file**: Remove entry

## System Commands Used

### User Management
- `useradd -m -s <shell> -G <groups> <username>` - Create user with home directory
- `userdel -r <username>` - Delete user and home directory
- `passwd <username>` - Set user password (interactive)
- `id <username>` - Check if user exists and get UID/GID
- `chown -R <user>:<group> <path>` - Fix file ownership

### Session Management
- `loginctl lock-session` - Lock current session (triggers greeter)
- `loginctl terminate-user <username>` - Kill all processes for a user
- `loginctl list-sessions` - List active sessions

### File Operations
- `cp -r <src> <dst>` - Copy directories recursively
- `mkdir -p <path>` - Create directories (with parents)

### Display Manager (SDDM)
- D-Bus interface at `org.freedesktop.DisplayManager`
- `SwitchToGreeter` method to show login screen

## State File

Location: `~/.local/share/create-test-user/users.list`

Format (one entry per line):
```
testuser1:2026-02-05
testuser2:2026-02-05
```

## File Structure

```
~/Projects/create_user/
├── create-test-user       # Main executable script
├── README.md              # This file
└── claudes_plan.md        # Planning document
```

## Implementation Notes

1. **Sudo check**: Script must verify root/sudo at start for create/delete operations
2. **Template user**: Use `$SUDO_USER` or current user as the source for configs
3. **Idempotent operations**: Check if user exists before create, handle missing users gracefully
4. **Config directories**: Create parent directories before copying (e.g., `~/.config/`, `~/.local/share/`)
5. **Optional configs**: Only copy waybar/mako if they exist in the source
6. **Error handling**: Exit with clear error messages if commands fail

## Troubleshooting

### SDDM Lock Screen Doesn't Show User Switcher

**Problem**: When locking your session, SDDM only shows a password prompt without an option to switch users.

**Cause**: This is common when SDDM is configured with autologin. The lock screen shows a simplified interface.

**Solutions**:

1. **Look for the user switcher**: Some SDDM themes have a subtle button/icon to switch users:
   - Check corners of the lock screen for a user icon or "Switch User" button
   - Look for a user avatar you can click to see other users

2. **Use the simplest method - Log out**:
   ```bash
   # Just log out and select the test user from SDDM
   # Your session will be preserved, you can switch back later
   ```

3. **Configure SDDM theme to show user list**:

   Edit `/etc/sddm.conf.d/theme.conf` (create if it doesn't exist):
   ```ini
   [Theme]
   # Your current theme
   Current=breeze

   # Enable user selection
   EnableAvatars=true
   ```

   Then restart SDDM:
   ```bash
   sudo systemctl restart sddm
   ```

4. **Use virtual terminal switching** (advanced):
   - Press `Ctrl+Alt+F2` to switch to VT2
   - Login as the test user
   - Start Hyprland: `uwsm start hyprland-uwsm.desktop`
   - Press `Ctrl+Alt+F1` to return to your session

### Can't Switch Back to Original User

If you're in the test user session and want to return:

1. **Lock the session**: Your lock screen should show your main user
2. **Use VT switching**: Press `Ctrl+Alt+F1` (your original session is usually on VT1)
3. **Log out**: Log out from the test user and select your main user from SDDM