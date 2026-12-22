# belaganet VPN — Android MVP

## Product scope

The first milestone is an Android smartphone app. Android TV, Windows, iOS and macOS are deferred; the Flutter foundation is retained so those platforms can be added later.

## No bundled servers

The client does not ship with VPN server addresses, credentials, WARP/Psiphon free profiles, or a free-server catalogue. A user adds their own server link, QR code, local config file, or subscription URL. The public free-profile endpoint used by upstream Hiddify has been removed from the application code and add-profile UI.

## Russian routing policy

The built-in `Traffic from Russia via Moscow` rule is enabled by default and is independent of handset locale, time zone, or detected country:

1. GeoSite: `country/geosite-ru.srs`
2. GeoIP: `country/geoip-ru.srs`
3. Domain suffixes: `ru`, `su`, `рф`
4. Outbound: `proxy` (the active VPN profile), **not** `direct`.

This is deliberate. On the phone, `direct` would leave through the handset's Wi-Fi/mobile ISP and bypass the Moscow hub. With the Moscow profile selected, all traffic remains in the tunnel to Moscow, where the existing Xray routing handles Russian destinations via Freedom and other destinations via the configured DE/NL balancer. Choose the Moscow profile for that routing model.

The .srs rule-set payloads are fetched from the upstream Hiddify Geo rule-set repository and cached/updated by Hiddify Core. The rule definitions and the default policy are part of this application build; the Geo data payloads are not hard-coded as stale database files in the APK.

## Build

Run the `belaganet Android APK` GitHub Actions workflow manually from the `belaganet-android` branch, or push a change to that branch. It prepares the current Hiddify Core version, builds the production Android APK, and uploads universal and ABI-specific APKs as a workflow artifact.

The workflow uses the repository's existing Hiddify Flutter/Core preparation action. No app-signing secrets are required for the initial personal test build; Gradle falls back to its debug signing config when no release keystore is supplied. Configure a private signing keystore before treating the APK as a long-term upgrade channel.

## Upstream attribution

belaganet VPN is a modified fork of Hiddify App and uses Hiddify Core / sing-box. Preserve the upstream copyright and licence notices and keep this fork's source available in accordance with the licence in `LICENSE.md`. This fork's changes are documented here and in the README.
