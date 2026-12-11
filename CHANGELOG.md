# Changelog

Notable changes to `deki-spi`. Engine and editor changes are in the
[engine changelog](https://github.com/dekiengine/deki-engine/blob/master/CHANGELOG.md).

A package's `minEngine` names the engine version it needs. Before 1.0 a
breaking change bumps the minor across the editor, the engine and every
package together, so a package with no changes of its own is still released
alongside one that has them.

## Unreleased

### Changed
- Code moved off C idioms, with no change in behaviour: `()` in place of
  `(void)` in parameter lists.

## 0.40.0

### Changed
- `minEngine` 0.40.0: built against engine 0.40.0. A build of this package
  from before does not load and is rebuilt.

## 0.22.0

### Changed
- Translations are keyed by the editor's names with their acronyms ("I2C Port",
  "SPI Host" rather than "I 2c Port", "Spi Host"), which the 0.22 editor shows.
- `minEngine` 0.22.0: built against engine 0.22.0. A build of this package
  from before does not load and is rebuilt.

## 0.20.0

### Changed
- `minEngine` 0.20.0: built against engine 0.20.0. A build of this package from before does not load and is rebuilt.

### Added
- The package: `IDekiSPIBus` and `IDekiSPIDevice`, the `DekiSPI` registry the
  platform's factory and the buses are found in, and `SPIBusComponent`, which
  starts a bus from the boot scene. A transfer has optional command and
  address phases, one, two or four data lines, a data/command pin level and a
  chip select that can stay asserted into the next transfer; long writes are
  queued for DMA and waited for. A queued transfer of four bytes or less is
  copied, so a command can be queued from the stack.
- `DeviceConfig::readClockHz`: a device read at a slower clock than it is
  written (a display written at 80 MHz and read back at 10), and
  `DeviceConfig::threeWire`, for a device that answers on MOSI.
