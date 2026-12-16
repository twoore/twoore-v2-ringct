# Twoore Maintainers

## Release Signing

Releases are signed with a GPG key. Fingerprint:

    5F99B3B4A6234C9996468F559B62B8008A9FCD78

                                                     
## Signing Policy

- A release is only valid if signed by a maintainer listed below.
- Current signers: twoore-dev (initial)

## Succession

If the current signer is unavailable for an extended period, a new
signer may be nominated by the community and added to this list.

## How to verify a release

    gpg --verify twoore-<version>.tar.gz.asc twoore-<version>.tar.gz
