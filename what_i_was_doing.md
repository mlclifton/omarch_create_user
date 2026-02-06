# Investigation Notes: Test User Session Issues

**Date:** 2026-02-05
**Status:** Primary fixes successful, secondary issues discovered during testing

## Problem Statement

The user reported two critical issues when switching to test users created by the `create-test-user` script:

1. **Omarchy keybindings not working**: SUPER+ESC (system menu) and SUPER+SPACE (walker app launcher) don't respond
2. **SDDM greeter freeze**: After logging into a test user, the screen shows only a cross cursor and appears frozen/unresponsive

## Investigation Summary - Session 1

### Root Cause Analysis

#### Issue 1: Non-functional Keybindings ✅ FIXED

**Root Cause:** Missing `~/.config/uwsm/` directory in test user home directories.

The script was copying Hyprland and Omarchy configs but **critically missed the UWSM (Universal Wayland Session Manager) configuration directory**. This directory contains:

- **`~/.config/uwsm/env`** - Essential session environment setup:
  ```bash
  export OMARCHY_PATH=$HOME/.local/share/omarchy
  export PATH=$OMARCHY_PATH/bin:$PATH
  ```

- **`~/.config/uwsm/default`** - Default terminal and editor configuration:
  ```bash
  export TERMINAL=xdg-terminal-exec
  export EDITOR=nvim
  ```

**Why this broke keybindings:**
- Omarchy commands are located in `~/.local/share/omarchy/bin/`
- Without the UWSM env file, this directory is **not in PATH**
- Hyprland keybindings reference commands like `omarchy-menu` and `omarchy-launch-walker`
- When pressed, these commands are not found → keybindings appear broken

**Key binding examples from `~/.local/share/omarchy/default/hypr/bindings/utilities.conf`:**
```
bindd = SUPER, SPACE, Launch apps, exec, omarchy-launch-walker
bindd = SUPER, ESCAPE, System menu, exec, omarchy-menu system
```

#### Issue 2: SDDM Greeter Freeze (Cross Cursor) ✅ RESOLVED

**Status:** Issue resolved after implementing UWSM config fix.

The session now starts properly without any freeze or cross cursor issue. The SDDM greeter functions correctly and the test user can log in successfully.

**Conclusion:** This was a secondary symptom of the missing UWSM configuration. Once the environment was properly set up, the session started correctly.

### System Architecture (Omarchy/Hyprland)

**Session Startup Flow:**
1. SDDM starts and user logs in
2. SDDM launches: `uwsm start -e -D Hyprland hyprland.desktop` (from `/usr/share/wayland-sessions/hyprland-uwsm.desktop`)
3. UWSM runs `wayland-wm-env@.service` which executes environment preloader
4. Environment is loaded from `~/.config/uwsm/env` → **Sets PATH with omarchy bins**
5. Hyprland starts and sources configs from `~/.config/hypr/hyprland.conf`
6. Hyprland config sources default bindings from `~/.local/share/omarchy/default/hypr/bindings/*.conf`
7. Autostart applications launch via `exec-once` directives

**Critical Dependencies:**
- UWSM must have proper config to set up PATH
- `~/.local/share/omarchy/bin/` must be accessible
- Omarchy commands (145+ commands following `omarchy-*` pattern) must be in PATH
- Session manager uses systemd user services for app management

## Fixes Implemented - Session 1

### Code Changes (create-test-user script)

**File:** `/home/mike/Projects/create_user/create-test-user`

Added three missing configuration copies to the `copy_configs()` function:

1. **UWSM session config (Lines 258-261)** - CRITICAL FIX:
   ```bash
   # UWSM session manager config (critical for PATH and environment setup)
   if ! copy_if_exists "${template_home}/.config/uwsm" "${test_home}/.config/uwsm" "UWSM session config"; then
       echo "Warning: UWSM config not found - omarchy commands may not be in PATH"
   fi
   ```

2. **systemd environment.d (Line 270)**:
   ```bash
   copy_if_exists "${template_home}/.config/environment.d" "${test_home}/.config/environment.d" "systemd environment.d"
   ```

3. **XDG autostart applications (Line 279)**:
   ```bash
   copy_if_exists "${template_home}/.config/autostart" "${test_home}/.config/autostart" "XDG autostart applications"
   ```

### Documentation Updates

**File:** `/home/mike/Projects/create_user/README.md`

Updated the "Configuration Copying" table to include:
- `~/.config/uwsm/` - UWSM session manager (PATH, env vars)
- `~/.config/environment.d/` - systemd user environment (if exists)
- `~/.config/autostart/` - XDG autostart applications (if exists)

## Testing Results - Session 1

### Test Environment
- Created: testuser1
- Method: Fresh user creation with fixed script
- Date: 2026-02-05

### ✅ Successful Tests

1. **User Creation** - testuser1 created successfully
2. **Config Verification** - All three new configs present:
   ```
   /home/testuser1/.config/uwsm/env         ✓
   /home/testuser1/.config/uwsm/default     ✓
   /home/testuser1/.config/autostart/       ✓
   /home/testuser1/.config/environment.d/   ✓
   ```
3. **Session Startup** - No SDDM freeze, Hyprland starts properly
4. **SUPER+ESC** - Omarchy system menu opens ✓
5. **SUPER+SPACE** - Walker launcher opens ✓
6. **Waybar** - Status bar appears ✓

### ⚠️ Issues Discovered During Testing

Three new issues were discovered after successful login:

#### Issue 3: Lock Screen Not Working

**Symptom:** Selecting "Lock" from omarchy system menu (SUPER+ESC) does nothing. No lock screen appears, no error shown.

**Status:** Under investigation

**Possible Causes:**
- hyprlock not configured properly
- Missing hyprlock.conf or hypridle.conf files
- Lock command failing silently
- Permissions issue with lock mechanism

**Investigation Needed:**
- Check if hyprlock config was copied: `~/.config/hypr/hyprlock.conf`
- Verify what command omarchy uses for locking: `cat $(which omarchy-lock-screen)`
- Check if hypridle is running: `systemctl --user status hypridle`
- Test manual lock: `hyprctl dispatch exec hyprlock` or `loginctl lock-session`

#### Issue 4: Walker Shows Only "Restart Walker"

**Symptom:** Walker app launcher (SUPER+SPACE) opens but only shows one option: "Restart Walker". No applications are listed.

**Status:** Under investigation

**Possible Causes:**
- Walker cache not initialized on first run
- Walker hasn't scanned application directories yet
- Missing XDG application paths in walker config
- Walker needs manual restart after first session startup
- Application directories not accessible to test user

**Investigation Needed:**
- Check walker config: `~/.config/walker/config.toml`
- Verify walker cache location and contents
- Check XDG application directories: `/usr/share/applications/`, `~/.local/share/applications/`
- Test walker rescan: Run `walker` from terminal and check output
- Compare walker config between template user and test user

**Expected Behavior:** Walker should show all installed applications (browsers, terminals, file managers, etc.)

#### Issue 5: Theme Not Displaying Correctly

**Symptom:** The visual theme doesn't look correct in test user session. Colors, wallpaper, or styling appear wrong or default.

**Status:** Under investigation

**Possible Causes:**
- `~/.config/omarchy/current/` directory structure broken
- Theme symlinks not working correctly
- Background image symlink broken
- Theme not properly initialized for new user
- Missing theme.name file or incorrect theme reference

**Investigation Needed:**
- Check theme directory structure: `ls -la ~/.config/omarchy/current/`
- Verify theme.name file: `cat ~/.config/omarchy/current/theme.name`
- Check background symlink: `ls -la ~/.config/omarchy/current/background`
- Compare theme structure between template and test user
- May need to run: `omarchy-theme-set "<theme-name>"` as test user

**Expected Behavior:** Test user should have same theme, colors, and wallpaper as template user

## Current Status - Session 1

### ✅ Completed Tasks

1. **Task #1:** Copy ~/.config/uwsm/ directory to test users - **DONE**
2. **Task #2:** Copy ~/.config/environment.d/ directory to test users - **DONE**
3. **Task #3:** Copy ~/.config/autostart/ directory to test users - **DONE**
4. **Task #4:** Investigate and fix SDDM greeter cross cursor/freeze issue - **RESOLVED** (fixed by UWSM config)
5. **Task #5:** Test complete session startup for test user - **PARTIALLY COMPLETE** (main fixes work, secondary issues found)

### 🔄 New Tasks Created

6. **Task #6:** Fix lock screen not working for test users - **PENDING**
7. **Task #7:** Fix Walker showing only "Restart Walker" option - **PENDING**
8. **Task #8:** Fix theme not displaying correctly for test users - **PENDING**

## Git Status

The repository has **uncommitted changes**:
- Modified: `create-test-user` (script with fixes)
- Modified: `README.md` (updated documentation)

**Note:** These changes should be committed once all issues are resolved and fully tested.

Previous commits:
- `af3ff41` - Fix user switching to work with SDDM autologin
- `d0c731c` - Initial commit: test user management script

## Next Investigation Steps

### Priority 1: Diagnose Remaining Issues

Run these diagnostic commands to understand the three new issues:

```bash
# === THEME INVESTIGATION ===
# Check theme structure
sudo ls -la /home/testuser1/.config/omarchy/current/
sudo cat /home/testuser1/.config/omarchy/current/theme.name 2>/dev/null

# Check if theme directory is a real directory or symlink
sudo file /home/testuser1/.config/omarchy/current/theme
sudo ls -la /home/testuser1/.config/omarchy/current/theme/

# Compare with template user
ls -la ~/.config/omarchy/current/
cat ~/.config/omarchy/current/theme.name

# === WALKER INVESTIGATION ===
# Check walker config
sudo cat /home/testuser1/.config/walker/config.toml | head -30

# Check walker cache (if exists)
sudo ls -la /home/testuser1/.cache/walker/ 2>/dev/null || echo "No walker cache"

# Check application directories accessible
sudo ls /home/testuser1/.local/share/applications/ 2>/dev/null
ls /usr/share/applications/ | head -20

# === LOCK SCREEN INVESTIGATION ===
# Check hyprlock config exists
sudo ls -la /home/testuser1/.config/hypr/ | grep -i lock
sudo ls -la /home/testuser1/.config/hypr/ | grep -i idle

# Check what omarchy lock command does
which omarchy-lock-screen
cat $(which omarchy-lock-screen)

# Check if hyprlock binary exists
which hyprlock

# Test if hypridle service is running (as test user)
# systemctl --user status hypridle
```

### Priority 2: Implement Fixes

Once diagnostics reveal the issues, likely fixes include:

**For Theme Issue:**
- May need to copy `~/.config/omarchy/current/` as a full directory, not just the parent
- Or run `omarchy-theme-set` command for new users after creation
- Ensure theme.name file and symlinks are properly created

**For Walker Issue:**
- May need to trigger walker to rescan applications on first login
- Could add walker restart to autostart sequence
- Might need to ensure XDG paths are correct in walker config

**For Lock Issue:**
- Ensure hyprlock.conf and hypridle.conf are copied to test user
- May need to copy additional lock-related configs
- Verify lock command has proper permissions

## Key Files and Locations

### Configuration Files (Template User)
- `~/.config/uwsm/env` - Session environment, PATH setup ✅ COPIED
- `~/.config/uwsm/default` - Terminal/editor defaults ✅ COPIED
- `~/.config/hypr/hyprland.conf` - Main Hyprland config ✅ COPIED
- `~/.config/hypr/hyprlock.conf` - Lock screen config (CHECK IF COPIED)
- `~/.config/hypr/hypridle.conf` - Idle behavior config (CHECK IF COPIED)
- `~/.config/omarchy/current/` - Current theme directory (CHECK STRUCTURE)
- `~/.config/walker/config.toml` - Walker launcher config ✅ COPIED
- `~/.local/share/omarchy/bin/` - Omarchy command directory (145+ commands) ✅ COPIED
- `~/.local/share/omarchy/default/` - Omarchy default configs ✅ COPIED
- `~/.config/environment.d/` - systemd environment variables ✅ COPIED
- `~/.config/autostart/` - XDG autostart desktop files ✅ COPIED

### System Files
- `/usr/share/wayland-sessions/hyprland-uwsm.desktop` - SDDM session entry
- `/usr/lib/systemd/user/wayland-wm-env@.service` - UWSM environment preloader

### State Files
- `~/.local/share/create-test-user/users.list` - Tracks created test users
- Current test users: testuser1 (created 2026-02-05)

## Important Notes for Future Context

1. **UWSM is critical**: The session manager handles environment setup and service management ✅ CONFIRMED
2. **PATH must include omarchy bins**: Without it, 145+ omarchy commands are inaccessible ✅ FIXED
3. **Omarchy uses systemd user services**: Apps are managed via `uwsm-app --` launcher
4. **Don't edit `~/.local/share/omarchy/`**: Read-only git repo, changes lost on update
5. **Config precedence**: User configs in `~/.config/` override defaults in `~/.local/share/omarchy/default/`
6. **Session startup is multi-stage**: SDDM → UWSM → systemd services → Hyprland → autostart ✅ WORKING
7. **Theme structure may need special handling**: Current theme directory might not copy correctly with simple cp -r
8. **Walker may need initialization**: First-run setup might be missing for new users
9. **Lock screen has dependencies**: hyprlock and hypridle configs must both be present

## Testing Results Summary

### What's Working ✅
- ✅ Test user creation
- ✅ UWSM config copied correctly
- ✅ Session starts without freeze
- ✅ Hyprland launches properly
- ✅ Omarchy keybindings functional (SUPER+ESC, SUPER+SPACE)
- ✅ Waybar displays
- ✅ PATH includes omarchy bins
- ✅ Basic desktop environment functional

### What's Not Working ⚠️
- ⚠️ Lock screen not functioning
- ⚠️ Walker app list empty (only shows "Restart Walker")
- ⚠️ Theme/appearance incorrect

### Overall Assessment
**Major Success:** The primary issues are resolved. Keybindings work, session starts properly, no SDDM freeze. The remaining issues are polish/quality-of-life problems that don't prevent basic usage.

## Troubleshooting Tips

**If keybindings still don't work:**
- Check PATH in test user: `systemctl --user show-environment | grep PATH` ✅ VERIFIED WORKING
- Verify omarchy bin exists: `ls -la ~/.local/share/omarchy/bin/ | head`
- Check if commands are executable: `which omarchy-menu` ✅ VERIFIED WORKING
- Review UWSM config was copied: `cat ~/.config/uwsm/env` ✅ VERIFIED WORKING

**If session doesn't start:**
- Login via VT (Ctrl+Alt+F2) ✅ NOT NEEDED (session starts)
- Start session manually: `uwsm start hyprland-uwsm.desktop`
- Watch output for errors
- Check systemd user services: `systemctl --user status` ✅ WORKING

**For lock screen issues:**
- Test manual lock: `hyprctl dispatch exec hyprlock`
- Check hyprlock service: `systemctl --user status hypridle`
- Verify hyprlock config exists: `ls ~/.config/hypr/hyprlock.conf`

**For walker issues:**
- Restart walker: `pkill walker && walker &`
- Force rescan: Check walker documentation for rescan command
- Verify app directories: `ls /usr/share/applications/`

**For theme issues:**
- Check current theme: `cat ~/.config/omarchy/current/theme.name`
- Re-apply theme: `omarchy-theme-set "Theme Name"`
- Verify background symlink: `ls -la ~/.config/omarchy/current/background`

## Next Actions

1. **Run diagnostic commands** - Gather information about the three new issues
2. **Analyze diagnostic output** - Identify specific causes
3. **Implement targeted fixes** - Update create-test-user script if needed
4. **Test fixes** - Verify all issues resolved
5. **Update documentation** - Record final solutions
6. **Commit changes** - Once fully tested and working
7. **Consider creating a post-creation setup script** - For things that need to run as the test user (theme setup, walker cache, etc.)

## References

- Omarchy documentation: https://omarchy.org/
- Hyprland wiki: https://wiki.hyprland.org/
- UWSM project: Universal Wayland Session Manager
- create-test-user script: `/home/mike/Projects/create_user/create-test-user`
- This investigation: `/home/mike/Projects/create_user/what_i_was_doing.md`
