# Arktic Launcher

Arktic Launcher is a custom Windows launcher under development for the Minecraft Java Edition server **arktic.kro.kr**.

It helps players install the required client modpack, keep it updated, and launch Minecraft from one application.

## Supported Environment

- Windows 10/11, 64-bit
- Minecraft Java Edition 1.21.4
- Fabric Loader
- .NET Framework 4.8

## Features

- Microsoft account sign-in using the OAuth 2.0 device authorization flow
- Minecraft Java Edition entitlement and profile verification
- Automatic installation of Minecraft, Java, and Fabric
- Client modpack updates distributed through Google Drive
- File integrity checks and update recovery
- Direct Minecraft launch
- Separate administrator and player applications

## Authentication and Privacy

Users authenticate on Microsoft's official verification page.
The launcher does not collect Microsoft account passwords.

Refresh credentials are encrypted locally using Windows DPAPI.
Signing out removes the launcher's locally stored credentials.

A valid Minecraft Java Edition entitlement is required.
The launcher does not provide offline authentication or bypass game ownership checks.

## Development Status

The launcher is currently in development.

Local tests and installation tests have been completed.
Microsoft authentication currently receives HTTP 403 from the Minecraft authentication endpoint, and approval for the application's access is being requested.

Successful authentication with a real account, authenticated game launch, and server connectivity have not yet been fully verified.

## Distribution

This repository currently provides project information.
Release downloads and further documentation will be added when available.

Minecraft game files, Java, and third-party mods are not included in this repository.

## Contact

Maintainer contact: REPLACE_WITH_YOUR_CONTACT

## Disclaimer

Arktic Launcher is an independent community project.
It is not an official Minecraft product and is not affiliated with or endorsed by Mojang Studios or Microsoft.
