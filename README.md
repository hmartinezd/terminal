# Venkoi Terminal

An Android point-of-sale application in the Venkoi product ecosystem, focused on sales workflows and the reliability required for everyday business use.

This public repository is a **development and controlled-pilot workspace**; it should not be interpreted as a claim of general production availability.

## What this project demonstrates

- **Android engineering:** Kotlin, Jetpack Compose, and modular Gradle development.
- **Product architecture:** Separating the Android application from a shared compatibility contract and a trusted administrative tool.
- **Offline operation:** Signed-license verification in the Android app without embedding license issuance authority in the client.
- **Delivery quality:** Testing, release validation, and documented deployment boundaries.

## Repository structure

| Module | Purpose |
| --- | --- |
| `SalesTerminal` | The Android sales application. |
| `LicenseContract` | Shared, versioned Kotlin/JVM license data contract. |
| `LicenseAdmin` | Separate trusted Kotlin/JVM administrative tool (not an Android app). |

For technical details, see [ARCHITECTURE.md](ARCHITECTURE.md). The project also maintains controlled pilot and validation documentation.

## About the wider product

Venkoi spans mobile applications, a web back office, and supporting services. This repository represents the Terminal portion of that work. Related components may be maintained in private repositories.

[Explore Venkoi](https://venkoi.com) · [Venkoi website repository](https://github.com/hmartinezd/venkoi)

> This repository is not a source for production keys, signing credentials, or private customer data.
