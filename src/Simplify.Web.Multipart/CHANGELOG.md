# Changelog

## [1.9.2] - 2026-12-17

### Dependencies

- Simplify.Web bump to 5.8.1
- HttpMultipartParser bump to 10.0.1

## [1.9.1] - 2026-12-17

### Fixed

- Avoid a null reference when the request has no `Content-Type` header.

## [1.9.0] - 2026-06-26

### Added

- `MultipartModel` base class which exposes the uploaded `Files` and allows binding the multipart form parameters to a strongly typed model (reusing the `Simplify.Web` model parser, so `[BindProperty]`, `[Exclude]`, `[Format]`, `IList<T>` properties and validation attributes are supported)
- .NET 10.0 explicit support

### Removed

- .NET 6.0 explicit support
- .NET 4.8 explicit support

### Changed

- `MultipartViewModel` now inherits from `MultipartModel` (fully backward compatible, still exposes the raw `Parameters` list)

### Dependencies

- Simplify.Web bump to 5.3
- HttpMultipartParser bump to 10.0.0

## [1.8.0] - 2024-06-05

### Dependencies

- Simplify.Web bump to 5.0
- HttpMultipartParser bump to 8.4.0

## [1.7.2] - 2023-08-26

### Dependencies

- HttpMultipartParser to 8.2.0 (PR#47)
- Simplify.Web bump to 4.7 (PR#48)

## [1.7.1] - 2023-02-11

### Dependencies

- HttpMultipartParser to 8.1.0 (PR#42)

### Removed

- Explicit .NET 5 support

## [1.7.0] - 2023-01-10

### Dependencies

- HttpMultipartParser to 8.0.0 (PR#41)

## [1.6.0] - 2022-07-24

### Dependencies

- HttpMultipartParser to 7.0.0 (PR#39)

## [1.5.0] - 2022-06-04

### Removed

- .NET Standard 2.0 support

### Added

- Explicit .NET Standard 2.1, .NET Framework 4.8 targeting

### Dependencies

- HttpMultipartParser to 6.0.1 (PR#37)

## [1.4.5] - 2022-05-18

### Added

- Explicit .NET 6 targeting

### Dependencies

- Simplify.Web bump to 4.6 (PR#36)

## [1.4.4] - 2022-03-13

### Dependencies

- HttpMultipartParser to 5.1.0 (PR#34)

## [1.4.3] - 2021-11-24

### Dependencies

- Simplify.Web bump to 4.5
- HttpMultipartParser to 5.0.1

## [1.4.2] - 2021-04-26

### Added

- .NET 5.0 explicit support

### Dependencies

- Simplify.Web bump to 4.4
