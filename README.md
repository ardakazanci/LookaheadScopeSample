# LookaheadScope in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/LookaheadScopeSample?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A list of cards where the one you tap expands, and a custom modifier node animates the content to its new position.

<img src="docs/preview.webp" width="400" alt="Cards expanding when tapped">

## How it works

- `LookaheadScope` calculates the target position before the animation runs.
- A custom `ApproachLayoutModifierNode` moves the content there with `DeferredTargetAnimation`.
- `animateFloatAsState` changes the height of the card.

## Compatibility

The sample was written for Compose 1.7.0-alpha08. Some experimental annotations it uses no longer exist in newer versions.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/lookaheadscopesample/MainActivity.kt).

## License

[MIT](LICENSE)
