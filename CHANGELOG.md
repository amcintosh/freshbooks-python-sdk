# FreshBooks Python SDK Changelog

## Unreleased

- Install `tzdata` on Windows, which has no system time zone database, so accounting datetimes in
  US/Eastern can be converted instead of raising `ZoneInfoNotFoundError`

## 1.4.1

- Fix `FilterBuilder` value encoding in the query string so values with `&`, `#`, `+`, spaces, and time zone
  offsets (such as `+02:00`) reach the API unchanged
- Fix `FilterBuilder.between()` to keep a bound of `0` instead of dropping it

## 1.4.0

- Drop support for python 3.8, 3.9 as they are end of life and no longer available on Ubuntu 26.04 LTS
  (and GitHub Actions runners).
- Fix `ZoneInfoNotFoundError` when reading accounting dates on systems without the legacy `US/Eastern`
  time zone name (Debian 13, Ubuntu 24.04+)

## 1.3.0

- Add Ledger Accounts resource
- Properly handle some project error messages
- `access_token_expires_at` is now set as UTC
- Handle new API version accounting and webhook event errors

## 1.2.1

- Improved error messages on authorization failures

## 1.2.0

- Add includes parameter to project-like `get` calls
- Allow API version header configuration
- Handle new API version accounting errors

## 1.1.0

- Added upload attachment and image resources
- Fixed `invoice_payment_options` create call (was not creating)
- Updated webhook event error handling for new FreshBooks API error strcuture
- Added list sort builder

## 1.0.1

- Fixed Identity "business_memberships" attribute to return Result objects

## 1.0.0

- Drop support for python 3.6 as it is end of life
- Added Bill Payments resource
- Added Service Rates resource
- Added Online Payments resource
- Additional configuration validation

## 0.8.0

- Added Bills and Bill Vendors APIs
- Allow includes for create, updates of accounting resources

## 0.7.1

- Fix equals filters for project-like resource

## 0.7.0

- (**BREAKING**) `client.current_user` is now a method, not a property for more consistency.
- Joining of ListResult objects with `__add__` to aid pagination of results, with example in README.

## 0.6.1

- Update documentation
- Minor test fixture updates
- Mark as Beta in pypi

## 0.6.0

- Date strings in Result objects now return as date and datetime objects. datetimes are zone-aware and normalized to UTC.
