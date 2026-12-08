# sfos-attest

Signs build provenance (SLSA v1) and a CycloneDX SBOM for a container image, as DSSE envelopes, and attaches them to the image in its OCI registry. SFOS's artifact check verifies them before it releases the image.

This repository holds release binaries only.

## Download and verify

```bash
VERSION=v0.1.0
curl -fsSLO https://github.com/sfos-ai/sfos-attest/releases/download/$VERSION/sfos-attest-linux-amd64
curl -fsSLO https://github.com/sfos-ai/sfos-attest/releases/download/$VERSION/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
chmod +x sfos-attest-linux-amd64
```

In CI, pin the checksum of the binary you use rather than downloading `SHA256SUMS` at build time.

## Make a build key

```bash
./sfos-attest-linux-amd64 -keygen ./build-key
```

Keep `build-signing-key.pem` as a CI secret. Give `build-public-key.pem` to SFOS in the registry credential.
