# Flutter Maps Polylines

A Flutter app that follows your location on Google Maps and draws the path you have travelled as a blue line, with a marker at your current position.

[Watch the demo](https://github.com/user-attachments/assets/32ea21d5-3c65-45d1-81b1-84aeacc8f80b)

## How it works

`geolocator` sends a new position after every 5 metres of movement. Each one is added to a polyline, the marker moves, and the camera follows.

## Set up the map key

1. Create a Maps SDK for Android key in the [Google Cloud Console](https://console.cloud.google.com/).
2. In `android/app/src/main/AndroidManifest.xml`, replace `YOUR_GOOGLE_MAPS_API_KEY` with it.
3. Do not commit the real key.

## Run it

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install).

```bash
flutter pub get
flutter run
```

## License

MIT. See [LICENSE](LICENSE).
