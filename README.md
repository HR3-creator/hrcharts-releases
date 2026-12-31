# HRCharts releases

Update feed for the HRCharts Mac app: the built app only (zipped, split into parts) and a signed
`latest.json`. No source code, keys or personal data. The app checks the Ed25519 signature in
`latest.json.sig` and every part's SHA-256 before it installs anything.

To install by hand, download the parts for your Mac (`arm64` = Apple Silicon, `x64` = Intel),
join them (`cat part-* > HRCharts.zip`), check the zip's SHA-256 against `latest.json`, unzip,
and move HRCharts.app to Applications.
