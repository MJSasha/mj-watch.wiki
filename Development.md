## Сборка

Kotlin · Jetpack Compose · Media3 · Go / SQLite. JDK 21, Android SDK 36, Build Tools 36.0.0, Gradle 8.13. Укажите SDK в `local.properties` или `ANDROID_HOME`; подготовьте серверные assets по [инструкции сервера](https://github.com/MJSasha/mj-watch/blob/main/server/README.md).

```sh
./gradlew :core:testDebugUnitTest :playback:testDebugUnitTest :app-mobile:lintDebug :app-tv:lintDebug
./gradlew :app-mobile:assembleDebug :app-tv:assembleDebug
```

[Состояние и ограничения](https://github.com/MJSasha/mj-watch/blob/main/STATUS.md) · [Контракты](https://github.com/MJSasha/mj-watch/blob/main/docs/contracts/README.md) · [Проверки](https://github.com/MJSasha/mj-watch/blob/main/docs/testing/ACCEPTANCE-REPORT.md) · [Дизайн](https://github.com/MJSasha/mj-watch/blob/main/design/README.md)

Программное декодирование аудио использует FFmpeg (LGPL 2.1 или новее) через расширение AndroidX Media3. Уведомления о лицензиях входят в APK. [Исходники и инструкции по пересборке и замене библиотеки](https://repo.maven.apache.org/maven2/io/put/media3-ffmpeg-decoder/1.11.1+1/media3-ffmpeg-decoder-1.11.1+1-ffmpeg-source.tar.xz) · [Репозиторий сборки и уведомления](https://github.com/putdotio/media3-ffmpeg-decoder/tree/v1.11.1%2B1).

Ключи и пароли шифруются Android Keystore; внешней аналитики нет.
