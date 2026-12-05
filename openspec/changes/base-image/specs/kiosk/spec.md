# Spec Delta

## Purpose

Defines the fullscreen browser on the device's local display: what it shows, which user it runs as, and how it stays visible and recovers without anyone touching the device.

## ADDED Requirements

### Requirement: Fullscreen status page
After boot, the device SHALL show a fullscreen browser on the attached HDMI screen with no browser UI (no address bar, tabs, menus or dialogs). It SHALL show the device's local status page, which displays at least the MoBro logo and the image version.

#### Scenario: Status page after boot
- **WHEN** the device boots with an HDMI screen attached
- **THEN** the screen shows the status page fullscreen, including the version, with no browser UI visible

### Requirement: Status page is local
The status page SHALL be served by the device itself and SHALL be reachable only from the device. It SHALL load without any network connection.

#### Scenario: No network
- **WHEN** the device boots with no network cable and no wifi
- **THEN** the status page still appears

#### Scenario: Not reachable from the LAN
- **WHEN** a PC on the same network requests the status page's address and port on the device's LAN IP
- **THEN** the connection is refused

### Requirement: Unprivileged browser
The browser and the display compositor SHALL run as the dedicated `kiosk` user, never as root and never as the user that runs `mobrod`.

#### Scenario: Process owner
- **WHEN** the processes on a running device are listed
- **THEN** the compositor and every browser process run as `kiosk`

### Requirement: Screen stays on
The screen SHALL NOT blank, dim or enter power saving while the device runs, and the mouse cursor SHALL NOT be visible.

#### Scenario: Long idle period
- **WHEN** the device runs for 30 minutes without any input
- **THEN** the status page is still visible and no cursor is shown

### Requirement: Input reaches only the page
A keyboard, mouse or touch screen attached to the device SHALL work on the page shown: clicks, taps and typing reach the page, because some MoBro dashboards have actions. Input SHALL NOT open developer tools, file, print or download dialogs, compositor menus or window switching, SHALL NOT switch to a text console, and touch gestures SHALL NOT navigate away from the page or zoom it. Shortcuts that close the browser lead back to the page through crash recovery.

#### Scenario: Tap on a dashboard action
- **WHEN** a page with a button is shown on a touch screen and the button is tapped
- **THEN** the page receives the tap and the button's action runs

#### Scenario: Browser shortcuts on a keyboard
- **WHEN** a keyboard is attached (for example the built-in keyboard of a Pi 400 or 500) and F12, Ctrl+Shift+I, Ctrl+O, Ctrl+P or Ctrl+S is pressed
- **THEN** no developer tools, dialog or other browser UI appears

#### Scenario: Compositor shortcuts and console switching
- **WHEN** Alt+Tab, Alt+F4 or Ctrl+Alt+F2 is pressed, or the mouse is clicked anywhere on the screen
- **THEN** no compositor menu or window switcher appears, and the screen doesn't switch to a text console

#### Scenario: Browser closed from the keyboard
- **WHEN** Ctrl+W is pressed
- **THEN** the page is back on screen within 15 seconds, with no browser UI visible

#### Scenario: Touch gestures
- **WHEN** a page is swiped horizontally from the edge or pinched on a touch screen
- **THEN** the page doesn't navigate back and isn't zoomed

### Requirement: Screen attached after boot
If the device boots without a screen, the kiosk SHALL show the status page once a screen is attached, without a reboot. While no screen is attached, the kiosk SHALL NOT restart its processes in a tight loop.

#### Scenario: Screen plugged in later
- **WHEN** the device boots with no HDMI screen attached and a screen is plugged in 5 minutes later
- **THEN** the status page appears on it within 15 seconds, with no browser UI visible

#### Scenario: No screen for a long time
- **WHEN** the device runs for 30 minutes with no screen attached
- **THEN** the kiosk processes have restarted at most once a minute on average

### Requirement: Crash recovery
If the browser, the compositor or the status page server exits for any reason, the kiosk SHALL restart it and show the status page again without user action, within 15 seconds. After a restart, no browser UI (such as a "restore pages" prompt) SHALL appear.

#### Scenario: Browser killed
- **WHEN** the browser process is killed
- **THEN** the status page is back on screen within 15 seconds, with no browser UI visible

#### Scenario: Compositor killed
- **WHEN** the compositor process is killed
- **THEN** the status page is back on screen within 15 seconds

#### Scenario: Status page server killed
- **WHEN** the `mobrod` process is killed
- **THEN** it is running again within 5 seconds
