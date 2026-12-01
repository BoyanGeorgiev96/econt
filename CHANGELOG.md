# Changelog

## Unreleased

- Update the test dependency `addressable` to 2.9.1 to address a security advisory.
- Update development Ruby to 4.0.10 and Bundler to 4.1.1.

## 0.1.1 — 2026-10-12

- Default demo API requests to HTTPS and update production configuration examples.
- Explicitly enable TLS certificate verification.
- Clarify that Econt supports HTTPS with Basic authentication; client-certificate
  authentication is a separate unsupported feature. Explicit HTTP URLs remain
  configurable, but TLS failures never cause an HTTP fallback.

## 0.1.0 — 2026-10-12

- Initial release of the Econt Ruby API client.
