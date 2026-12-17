# Release notes

## Upcomming

- Add product ID support for TK1Q, TK1-1 and TK1 Unlocked Castor.
- Add support for the common app request GetAppNameVersion().
- Extends NameVersion with a platform version.

## v1.4.0

This release adds support for the newer features in the Castor version
of TKey, such as reset.

- Add support for resetting a TKey. Includes detecting if the TKey
  supports it.
- Add helper methods for reconnecting to the same TKey after a reset.
- Add option to disable functionality requiring USB and remote port
  close detection.
- Add function to detect if firmware is running: FirmwareActive().
- Connect() can now enumerate and find a TKey if the port argument is
  the empty string.

Complete
[changelog](https://github.com/tillitis/tkeyclient/compare/v1.3.1...v1.4.0).

## v1.3.1

- Treat USS digest for product ID 8 (TKey Unlocked) like Bellatrix to
  be backwards compatible with everyone who has an Unlocked who use it
  as Bellatrix.

Complete
[changelog](https://github.com/tillitis/tkeyclient/compare/v1.3.0...v1.3.1).

## v1.3.0

- Version v1.2.0 and earlier had a protocol vulnerability leaving some
  USSs unused. A CDI generated from use of this package might be
  changed since earlier versions! Read more here:

  https://github.com/tillitis/tkeyclient/security/advisories/GHSA-4w7r-3222-8h6v

- Adds new option function WithFullUss() for use with Connect().

Complete
[changelog](https://github.com/tillitis/tkeyclient/compare/v1.2.0...v1.3.0).

## v1.2.0

- Detect new Castor USB VID/PID and older TKey models.
- Include helpful list of UDI Product ID.
- Update x/crypto to v0.40.0.

Complete
[changelog](https://github.com/tillitis/tkeyclient/compare/v1.1.0...v1.2.0).


## v1.1.0

- Change license to BSD-2-Clause
- Follow REUSE specification, see https://reuse.software/
- Return payload even if NOK is set in header
- Update max app size to 128 kiB
- Reset read timeout to disabled in GetNameVersion
- Add function SetReadTimeoutNoErr, to use nicely with defer
- Update golanglint-ci
- Introduce use of safecast

Complete
[changelog](https://github.com/tillitis/tkeyclient/compare/v1.0.0...v1.1.0).


## v1.0.0
Going to version 1.0.0 to indicate that tkeyclient is stable and
production ready, according to Semantic Versioning.

- Bumping go dependencies.
- Removing stray dependency go-winres.
- Go lint using golangci-lint-action in CI.
- Updating README and copyright notice


## v0.0.8
Update dependencies. Updating the serial package to keep tkeyclient
buildable on darwin with go 1.21.

- go.bug.st/serial v1.6.1
- golang.org/x/crypto v0.13.0
- golang.org/x/sys v0.12.0


## v0.0.7

Just ripped from

https://github.com/tillitis/tillitis-key1-apps

No semantic changes.
