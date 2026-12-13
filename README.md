# Дмитрий Литун | Android Developer

![Profile views](https://komarev.com/ghpvc/?username=dlitun&color=334155&style=flat-square)

Разрабатываю Android-приложения на Kotlin. Работая UX/UI-дизайнером в Rubetek, сверстал несколько экранов на Jetpack Compose и вместе с Android-командой дорабатывал интерфейс приложения.

## Опыт Android-разработки

**MiraTrack** - Android-приложение для отслеживания цикла. Участвовал в разработке в рамках командной практики AndroidSprint с октября по декабрь 2026 года.

- **Экран аналитики.** Реализовал четыре графика, подключил данные активного профиля из Room и добавил автоматические тесты.
- **Расписание приёма лекарств.** Реализовал на Kotlin расчёт времени следующего приёма с учётом дней недели, дат курса и часового пояса. В репозитории настроил сохранение лекарства и расписания в одной транзакции Room.

[Подробный кейс MiraTrack](https://miratrack-dlitun.vercel.app/) · [История публикации в Google Play](https://appsxray.com/app/com.woman.calendars)

<table>
  <tbody>
    <tr>
      <td align="center"><img src="assets/miratrack-analytics.gif" width="144" alt="Переключение графиков на экране аналитики MiraTrack" /></td>
      <td align="center"><img src="assets/miratrack-schedule.gif" width="144" alt="Два скриншота MiraTrack с напоминаниями о лекарствах и выбором времени приёма" /></td>
    </tr>
    <tr>
      <td align="center">Экран аналитики</td>
      <td align="center">Расписание лекарств</td>
    </tr>
  </tbody>
</table>

## Что умею

- Создаю экраны на Jetpack Compose и XML, настраиваю навигацию и управляю состоянием интерфейса.
- Подключаю REST API, сохраняю и кэширую данные локально, обрабатываю состояния загрузки и ошибки.
- В учебном проекте [RecipeComposeApp](https://github.com/dlitun/RecipeComposeApp) (март - октябрь 2026) вынес работу с данными в репозиторий. [ViewModel](https://github.com/dlitun/RecipeComposeApp/blob/main/app/src/main/java/com/example/recipecomposeapp/features/categories/presentation/CategoriesViewModel.kt) передаёт экрану список категорий, состояние загрузки и ошибки через StateFlow.
- Пишу модульные, интеграционные и UI-тесты. В [GitHub Actions](https://github.com/dlitun/RecipeComposeApp/actions/workflows/ci.yml) настроил запуск модульных тестов, Android Lint и сборку debug APK.

## Стек и инструменты

![Kotlin, Jetpack Compose, Android Studio, Gradle, Git, GitHub Actions и Figma](https://go-skill-icons.vercel.app/api/icons?i=kotlin,jetpackcompose,androidstudio,gradle,git,githubactions,figma&theme=light)

![Room](https://img.shields.io/badge/Room-334155?style=flat-square) ![Retrofit](https://img.shields.io/badge/Retrofit-334155?style=flat-square) ![Hilt](https://img.shields.io/badge/Hilt-334155?style=flat-square)

- **Android и UI** - Kotlin, Android SDK, Jetpack Compose, Material 3, XML Layouts, Jetpack Navigation.
- **Архитектура** - MVVM, ViewModel, Repository Pattern, внедрение зависимостей через Hilt.
- **Асинхронность** - Kotlin Coroutines, Flow, StateFlow.
- **Сеть и хранение** - Retrofit, Room, DataStore.
- **Разработка** - Android Studio, Gradle Kotlin DSL, Git, GitLab, GitHub Actions (CI).

## Продуктовый дизайн в Rubetek

С нуля создал в Figma и внедрил дизайн-систему для iOS, Android и планшетов. Собрал библиотеку UI-компонентов и обновил более 5 000 макетов.

<table>
  <tbody>
    <tr>
      <td><a href="https://www.figma.com/design/XqCrpLzUdok6Hyiafm3eTM/Design-System?node-id=418-47348"><img src="assets/rubetek-design-system.webp" width="222" alt="Rubetek - дизайн-система для iOS, Android и планшетов. Открыть в Figma." /></a></td>
      <td><a href="https://figma.com/design/3LJ25jRr4STyJfWGk1MgVP/Rubetek--iOS---Android-?node-id=8816-326718"><img src="assets/rubetek-ios-android.webp" width="222" alt="Rubetek - макеты приложения для iOS и Android. Открыть в Figma." /></a></td>
    </tr>
    <tr>
      <td align="center"><strong><a href="https://www.figma.com/design/XqCrpLzUdok6Hyiafm3eTM/Design-System?node-id=418-47348">Дизайн-система в Figma</a></strong></td>
      <td align="center"><strong><a href="https://figma.com/design/3LJ25jRr4STyJfWGk1MgVP/Rubetek--iOS---Android-?node-id=8816-326718">Макеты iOS и Android</a></strong></td>
    </tr>
  </tbody>
</table>
