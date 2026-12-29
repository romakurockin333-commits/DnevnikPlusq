ДНЕВНИК+ — Android-проект

Это исходный проект Android-приложения, который упаковывает текущий веб-дневник в полноэкранное Android-приложение WebView.
Данные дневника сохраняются локально на устройстве через localStorage. Приложение не требует аккаунта и не запрашивает доступ к интернету.

КАК ПОЛУЧИТЬ APK:
1. Установите Android Studio с официального сайта: https://developer.android.com/studio
2. Распакуйте архив DnevnikPlusAndroid.zip.
3. В Android Studio выберите Open и укажите распакованную папку DnevnikPlusAndroid.
4. Дождитесь Gradle Sync. При запросе установите Android SDK Platform 35 и JDK 17.
5. Для обычного APK: Build → Build Bundle(s) / APK(s) → Build APK(s).
6. APK появится в app/build/outputs/apk/debug/app-debug.apk.
7. Перенесите APK на телефон и откройте его. Android может попросить разрешить установку приложений из выбранного источника.

Для публикации/распространения используйте Build → Generate Signed Bundle / APK и создайте собственный ключ подписи. Не теряйте keystore и пароль.

ТЕХНИЧЕСКИ:
- applicationId: ru.dnevnikplus.app
- minSdk: 24 (Android 7.0+)
- versionName: 1.0
- Полноэкранный интерфейс без браузерной строки.
- Встроенная копия сайта находится в app/src/main/assets/.

АЛЬТЕРНАТИВА: ОБЛАЧНАЯ СБОРКА БЕЗ ANDROID STUDIO
В проект добавлен GitHub Actions workflow (.github/workflows/build-apk.yml).
После загрузки всего содержимого проекта в репозиторий GitHub:
1. Откройте вкладку Actions.
2. Выберите Build DnevnikPlus APK.
3. Нажмите Run workflow.
4. Когда сборка завершится успешно, откройте её запуск и скачайте артефакт
   DnevnikPlus-debug-apk. Внутри будет app-debug.apk.
Для этого нужен аккаунт GitHub. Репозиторий можно сделать приватным.
