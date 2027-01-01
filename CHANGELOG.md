# Changelog

## [Unreleased]

## [0.4.8] - 2027-01-01
### Changed
- Maintenance and internal updates.

## [0.4.7] - 2026-12-09
### Changed
- Maintenance and internal updates.

## [0.4.6] - 2026-12-02
### Changed
- CSP allows Cloudflare Web Analytics (`static.cloudflareinsights.com`, `cloudflareinsights.com`).
- Stopped caching `env.config.js` in nginx.

## [0.4.5] - 2026-11-22
### Added
- Add a statistics counting script and a Content-Security-Policy header.

### Fixed
- Show the Devnet link only when configured or running on devnet.
- Detect HTTP errors in health probes and handle SPA deep links in nginx.

## [0.4.4] - 2026-10-12
### Changed
- Maintenance and internal updates.

## [0.4.3] - 2026-10-08
### Changed
- Maintenance and internal updates.

## [0.4.2] - 2026-10-05
### Changed
- Build and publish Docker images from the `iep-release` pipeline instead of `iep-docker`.

## [0.4.1] - 2026-07-06
### Changed
- Re-initialized as a modern Angular 20 project (Node 22, npm ci); layout/responsiveness refinements.

## [0.3.x and earlier]

# Release 0.3.3

# Release 0.3.2
- added network to website title (mainnet/testnet)

# Release 0.3.1
- added build and start script to npm script section
- Added git ignore file to exclude files from beeing commited
- Add missing jshintrc and prevent auto browser opening in docker container
- moved base app folder to root. renamed npm package name
- docker docker build. added nginx config used to serve dist files
- added docker build script
- upgrade dependencies
- changed image name to decentage/XXXX:latest
- changed image name in build script
- update angular version
- dependabot config
- removed package-lock.json file
- log request urls
- adjust browsersync to take port and public path from process env
- using docker nginx template mechanism
- removed node_env variable used for npm build
- added default value for NGINX_PATH and remove trailing slash in nginx config template
- run local gulp and bower
- envsub for config file in dev mode
- added env file replacement mechanism
