# Changelog

## [1.1.0] - 2026-07-27

### Fixed
- Installing the app in the Open OnDemand dev sandbox (`~/ondemand/dev`) no longer
  fails with "Host not permitted". Apps there run with `RACK_ENV=development`,
  where Sinatra restricts the `Host` header to localhost and `*.test`; the portal
  FQDN is now permitted when Passenger serves the app. A plain `rackup` on a
  workstation keeps Sinatra's default protection.

### Changed
- Move the manifest category from `Files` to `Clusters`
- Show "Add a Public Key" above "Registered Public Keys"
- Lighten the textarea placeholder color

## [1.0.0] - 2026-06-22

### Added
- Web-based interface for managing SSH public keys in `~/.ssh/authorized_keys`
- List registered public keys with type, SHA256 fingerprint, and comment
- Add a new public key with format validation via `ssh-keygen -lf`
- Delete a public key identified by its fingerprint
- Duplicate key detection by fingerprint comparison
- Automatic enforcement of `~/.ssh` (700) and `authorized_keys` (600) permissions
- CSRF protection via `Rack::Protection::AuthenticityToken` with a persistent session secret
- Navbar with page-reload link and Open OnDemand dashboard link
- Admin-configurable appearance via `appearance.yml` (navbar, body, and button colors)
