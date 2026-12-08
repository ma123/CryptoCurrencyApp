# Crypto Currency App

An Android app that lists cryptocurrencies by market rank and shows details for each coin: description, tags, and the team behind it. Built with Jetpack Compose and clean architecture.

Data comes from the free [CoinPaprika API](https://api.coinpaprika.com). No API key is required.

## Features

- **Coin list** ordered by rank, showing the rank, name, symbol, and whether the coin is active or inactive.
- **Coin detail**: description, tags shown as chips, and a list of team members with their positions.
- Loading indicator and error message when the API cannot be reached.

The app shows rankings and project information, not live prices.

## Tech stack

| Area | Library |
| --- | --- |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM, clean architecture with use cases |
| Dependency injection | Hilt |
| Networking | Retrofit, OkHttp, Gson |
| Async | Kotlin coroutines and Flow |

## Architecture

```text
app/src/main/java/com/example/cryptocurrencyapp/
├── common/           Constants (BASE_URL) and the Resource wrapper
├── data/
│   ├── remote/       Retrofit CoinPapricaApi and DTOs
│   └── repository/   CoinRepository interface
├── di/               Hilt AppModule
├── domain/
│   ├── model/        Coin and CoinDetail
│   ├── repository/   CoinRepositoryImpl
│   └── use_case/     GetCoinsUseCase, GetCoinUseCase
└── presentation/
    ├── coin_list/    List screen and ViewModel
    └── coin_detail/  Detail screen, tags, team list, ViewModel
```

Each use case returns a `Flow<Resource<T>>` that emits `Loading`, then `Success` or `Error`. The ViewModels turn that into screen state.

Endpoints:

```text
GET https://api.coinpaprika.com/v1/coins
GET https://api.coinpaprika.com/v1/coins/{coinId}
```

## Getting started

### Requirements

- Android Studio (Hedgehog or newer recommended)
- JDK 17
- An Android device or emulator with Android 7.0 (API 24) or newer, with internet access

### Build and run

Open the project in Android Studio and press **Run**, or from the command line:

```bash
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

## Notes

- CoinPaprika's free API is rate limited; heavy use may return errors for a while.
- Dependencies date from 2023 (Compose BOM 2023.03, compile SDK 33). Android Studio may suggest upgrades; the project builds as is with JDK 17.

This is a learning project that demonstrates clean architecture with use cases, Retrofit, and Hilt in a Compose app.
