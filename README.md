# NavigationDemo — лабораторная работа №9 «Navigation 3 и NavDisplay»

Учебное приложение с тремя экранами (**Home**, **Welcome**, **Profile**) на Navigation 3: стек возврата, сериализуемые навигационные ключи и передача имени пользователя между экранами.

## Задание

1. Создать проект **NavigationDemo**.
2. Объявить сериализуемые ключи навигации `HomeScreen`, `WelcomeScreen(name)`, `ProfileScreen` в `sealed`-стиле (три `@Serializable` типа).
3. Создать экраны `Home`, `Welcome`, `Profile`.
4. Создать стек возврата через `rememberNavBackStack(HomeScreen)` и подключить `NavDisplay` с `entryProvider`.
5. Реализовать переходы:
   - Home → Welcome с передачей введённого имени в аргументе `WelcomeScreen(userName)`;
   - Welcome → Profile;
   - Profile → Home с очисткой стека до первого экрана;
   - системная кнопка «Назад» снимает последний экран (`removeLastOrNull`).

## Что реализовано

- **`NavKeys.kt`**:
  - `@Serializable data object HomeScreen : NavKey`
  - `@Serializable data class WelcomeScreen(val name: String) : NavKey`
  - `@Serializable data object ProfileScreen : NavKey`
- **`screens/Home.kt`** — поле ввода имени (`CustomTextField`) и кнопка **Register**, вызывающая `onNavigation(WelcomeScreen(userName))`.
- **`screens/Welcome.kt`** — приветствие `Welcome $name` и кнопка **Set up your Profile**, ведущая на `ProfileScreen`.
- **`screens/Profile.kt`** — надпись «Setup your profile» и кнопка **Go Home**, вызывающая `onClearBackStack()`.
- **`MainActivity.kt`**:
  - `rememberNavBackStack(HomeScreen)` — стартовый стек;
  - `onNavigation = { backStack.add(it) }`;
  - `onClearBackStack` — цикл `while (backStack.size > 1) backStack.removeLastOrNull()`;
  - `NavDisplay(backStack, onBack, entryProvider)` с `entry<HomeScreen>`, `entry<WelcomeScreen>(metadata = ...) { key -> Welcome(onNavigation, key.name) }`, `entry<ProfileScreen>`;
  - для `WelcomeScreen` показана передача метаданных `metadata = mapOf("extraDataKey" to "extraDataValue")`.
- **Сборка**: добавлены `androidx.navigation3:navigation3-runtime:1.0.0-alpha05`, `androidx.navigation3:navigation3-ui:1.0.0-alpha05`, `kotlinx-serialization-core/json:1.9.0` и плагин `org.jetbrains.kotlin.plugin.serialization:2.2.10`.

## Сценарий проверки

1. Запустить приложение — открывается экран Home.
2. Ввести имя (например, `Роман`) и нажать **Register** — открывается Welcome с текстом `Welcome Роман`.
3. Нажать **Set up your Profile** — открывается Profile.
4. Системная кнопка «Назад» возвращает на Welcome, затем на Home (стек снимается по одному экрану).
5. Снова дойти до Profile и нажать **Go Home** — стек очищается до Home, при следующем «Назад» приложение закрывается.

## Технологии

Kotlin 2.2.10, Jetpack Compose (BOM 2026.02.01), Material 3, Navigation 3 1.0.0-alpha05, kotlinx.serialization 1.9.0, Gradle 9.6.0, AGP 9.4.1, `compileSdk = 37`, `minSdk = 27`.

```bash
./gradlew assembleDebug
```

## История коммитов

- `Start project` — стартовый шаблон Empty Activity.
- `Добавлены Navigation 3, плагин сериализации и зависимости kotlinx.serialization`.
- `Объявлены навигационные ключи HomeScreen, WelcomeScreen и ProfileScreen`.
- `Созданы экраны Home, Welcome и Profile`.
- `Создан NavDisplay со стеком возврата и entryProvider`.
- `Настроены переходы по кнопкам Register, Set up your Profile и Go Home`.
- `Обновлён README`.
