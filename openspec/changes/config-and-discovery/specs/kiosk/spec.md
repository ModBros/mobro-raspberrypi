# Spec Delta

## ADDED Requirements

### Requirement: Status page shows the device state
While MoBro isn't on screen, the status page SHALL show the current state: starting, waiting for network, searching, not found, connection lost, or config error. It SHALL also show the device's IP addresses, its hostname, the wifi SSID if configured, and the version. When the data partition isn't mounted, it SHALL say so alongside the normal state. It SHALL update without a reload when the state changes.

#### Scenario: Searching
- **WHEN** the device has an IP address and discovery is running
- **THEN** the status page shows "searching", the device's IP and hostname, and the discovery mode

#### Scenario: No network
- **WHEN** no ethernet cable is connected and no wifi is configured
- **THEN** the status page says that no network is available, and tells the user to connect a cable or set wifi in `mobro.toml`

#### Scenario: Wifi fails
- **WHEN** wifi is configured but the device can't connect to it
- **THEN** the status page names the SSID, says the connection failed, and keeps retrying. The password isn't shown.

#### Scenario: Data partition unavailable
- **WHEN** the data partition can't be mounted
- **THEN** the status page shows that storage is unavailable, so the last host and persistent logs aren't kept, alongside the normal state

#### Scenario: Config error
- **WHEN** the config file was rejected
- **THEN** the status page lists every problem with its setting, and its line for syntax errors and unknown keys, alongside the normal state

### Requirement: Page switches without a browser restart
The kiosk SHALL switch between the status page and the MoBro UI by navigating the running browser, without restarting it.

#### Scenario: MoBro found
- **WHEN** discovery finds MoBro while the status page is shown
- **THEN** the same browser process navigates to the MoBro URL

#### Scenario: Connection lost
- **WHEN** the connection to MoBro is lost
- **THEN** the same browser process navigates back to the status page

### Requirement: Browser control stays local
Only processes on the device itself SHALL be able to control the browser. Control SHALL NOT be reachable from the network, and pages loaded in the browser SHALL NOT be able to use it.

#### Scenario: Control port from the LAN
- **WHEN** a PC on the same network connects to the browser's remote control port on the device's LAN IP
- **THEN** the connection is refused

#### Scenario: Control from a web page
- **WHEN** a page loaded in the kiosk tries to open a connection to the browser's control endpoint
- **THEN** the browser rejects it

### Requirement: MoBro restored after a browser crash
If the browser restarts, the page's renderer crashes, or a page load fails while the device is connected to MoBro, the kiosk SHALL navigate back to the MoBro URL without waiting for a new discovery.

#### Scenario: Browser killed while MoBro is shown
- **WHEN** the browser process is killed while MoBro is shown
- **THEN** MoBro is back on screen within 20 seconds

#### Scenario: Page crashed while MoBro is shown
- **WHEN** the page's renderer process is killed while MoBro is shown, for example by the out-of-memory killer, and the health checks keep passing
- **THEN** MoBro is back on screen within 20 seconds

#### Scenario: Slow page load on a small board
- **WHEN** MoBro is found on a Zero 2 W and the dashboard keeps the page busy for 10 seconds while it loads
- **THEN** the browser is not restarted, and MoBro is shown once it has loaded

#### Scenario: MoBro page failed to load
- **WHEN** the device is connected but the MoBro page shows the browser's error page, for example after a network drop during loading
- **THEN** the kiosk loads MoBro again, and MoBro is on screen within 10 seconds of it serving the page

### Requirement: Bounded memory with MoBro shown
On a Zero 2 W (512 MB) showing the MoBro dashboard, available memory SHALL stay at or above 100 MB after 24 hours.

#### Scenario: 24 hours of MoBro on the Zero 2 W
- **WHEN** a Zero 2 W shows the default dashboard of the current MoBro desktop release for 24 hours
- **THEN** `MemAvailable` in `/proc/meminfo` is at least 100 MB, and MoBro is still on screen
