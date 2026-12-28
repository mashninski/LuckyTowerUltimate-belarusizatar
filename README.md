# Lucky Tower Ultimate па-беларуску

Поўны аматарскі пераклад гульні **[Lucky Tower Ultimate](https://store.steampowered.com/app/1700270/)** на беларускую мову (клясычны правапіс, тарашкевіца). Перакладзена ўсё: дыялёгі, мэню, налады, падказкі, канцоўкі і тытры (≈9900 радкоў). Жарты, рыфмы і загадкі не перакладаліся даслоўна, а адаптаваліся.

**Аўтар перакладу:** mashninski · Telegram: [t.me/mashninski](https://t.me/mashninski)

**Вэрсія перакладу:** 1.0 · **Гульня:** Steam build 25727595 · **[⬇️ Спампаваць](https://github.com/mashninski/LuckyTowerUltimate-belarusizatar/releases/latest/download/LuckyTowerUltimate_Belarusian_v1.0.zip)** (1,2 МБ)

<br>

### Як усталяваць

1. Спампуй архіў.
2. Адкрый папку гульні. У Steam: правая кнопка на *Lucky Tower Ultimate* → Кіраваньне → Прагледзець лякальныя файлы.
3. Распакуй увесь архіў у гэтую папку, каб `winhttp.dll` і папка `BepInEx` ляжалі побач з `Lucky Tower Ultimate.exe`. Калі Windows спытае пра замену файлаў, адкажы «Так».
4. Запусьці гульню праз Steam і выберы Settings → Other → Language → «Беларуская». Гульня запомніць выбар.

Сапраўднасьць архіва можна праверыць па SHA-256: `8553099d43129cbf23338f2df99c8625298b583a1d2b26e49197ddf574ed3f22`

<br>

### Што зьмяняецца ў папцы гульні

Дадаюцца `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt`, `README_BE.txt`, `README_EN.txt` і папка `BepInEx`. Файлы гульні не мяняюцца: пераклад падключаецца падчас запуску праз BepInEx, таму абнаўленьні Steam яго не выдаляюць.

<br>

### Калі нешта ня так

- **Мовы «Беларуская» няма ў сьпісе.** Архіў распакаваны ва ўкладзеную папку. Перанясі файлы на ўзровень вышэй, да `Lucky Tower Ultimate.exe`.
- **Антывірус лаецца на `winhttp.dll` ці выдаліў яго.** Гэта загрузчык BepInEx, на яго часта ілжыва рэагуюць антывірусы. Дадай папку гульні ў выключэньні і распакуй архіў нанова.
- **У цябе ўжо ёсьць моды на BepInEx 5.** Скапіюй толькі папку `BepInEx\plugins\BelarusianLocalization\`.
- **Пасьля абнаўленьня гульні частка тэксту па-ангельску.** Гэта новыя радкі, іх дадасьць наступная вэрсія перакладу.
- **Пасьля абнаўленьня гульня не запускаецца.** Выдалі `winhttp.dll`, гульня запусьціцца без перакладу.
- **Гульня адкрылася ў акне.** Налады → Графіка → поўнаэкранны рэжым.

<br>

### Steam Deck і Linux

Пад Proton BepInEx трэба ўключыць уручную. Распакуй архіў, як апісана вышэй, потым у Steam: правая кнопка на гульні → Уласьцівасьці → Агульныя → Парамэтры запуску. Устаў:

```
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

<br>

### Як выдаліць

Выдалі з папкі гульні `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt`, `README_BE.txt`, `README_EN.txt` і папку `BepInEx`. Калі ёсьць іншыя моды на BepInEx, выдалі толькі `BepInEx\plugins\BelarusianLocalization\`. Захаваньні не чапаюцца.

<br>

### Вядомыя абмежаваньні

- «Failed connecting to Steam.» на застаўцы застаецца па-ангельску: мова ў гэты момант яшчэ не загружаная.
- Пра памылкі пішы ў [Issues](https://github.com/mashninski/LuckyTowerUltimate-belarusizatar/issues): месца ў гульні, цытата, па магчымасьці скрыншот.

<br>

### Па-расейску / In English

<details>
<summary>Как установить</summary>

1. Скачайте архив по ссылке «Спампаваць» выше.
2. В Steam: правой кнопкой по *Lucky Tower Ultimate* → Управление → Просмотреть локальные файлы.
3. Распакуйте всё содержимое архива в эту папку, чтобы `winhttp.dll` и папка `BepInEx` лежали рядом с `Lucky Tower Ultimate.exe`.
4. Запустите игру и выберите Settings → Other → Language → «Беларуская».

Антивирус ругается на `winhttp.dll`: это загрузчик BepInEx, добавьте папку игры в исключения и распакуйте архив заново. Steam Deck / Linux: в параметрах запуска впишите `WINEDLLOVERRIDES="winhttp=n,b" %command%`. Удаление: удалите `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt`, `README_BE.txt`, `README_EN.txt` и папку `BepInEx`.
</details>

<details>
<summary>How to install</summary>

1. Download the archive via the «Спампаваць» link above.
2. In Steam: right-click *Lucky Tower Ultimate* → Manage → Browse local files.
3. Extract everything into that folder, so that `winhttp.dll` and the `BepInEx` folder sit next to `Lucky Tower Ultimate.exe`.
4. Start the game and choose Settings → Other → Language → «Беларуская».

Antivirus flags `winhttp.dll`: it's the BepInEx loader, add the game folder to exclusions and extract again. Steam Deck / Linux: set launch options to `WINEDLLOVERRIDES="winhttp=n,b" %command%`. Uninstall: delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt`, `README_BE.txt`, `README_EN.txt` and the `BepInEx` folder. No game files are modified.
</details>

<br>

### Пра праект

Пераклад зроблены з ангельскай па глясарыі з ≈590 тэрмінаў. Шэсьць праходаў вычыткі: аўтаматычныя праверкі, русізмы і калькі, правапіс і граматыка, каламбуры, адзінства тэрміналёгіі, фінальная выбарка.

Пераклад падключае плагін для BepInEx 5 + HarmonyX, шрыфт Open Sans дадае літары і, ў, ґ і ’. У рэпазыторыі: `translation/be.json` — пераклад, `plugin/` — зыходны код плагіна (C#, net472). Арыгінальных рэсурсаў гульні тут няма.

<details>
<summary>Зборка плагіна</summary>

Патрэбныя .NET SDK, BepInEx 5.4.23.5 і ўсталяваная гульня:

```
dotnet build plugin/BelarusianLocalization.csproj -c Release -p:GameManaged="<папка гульні>\Lucky Tower Ultimate_Data\Managed" -p:BepInExCore="<BepInEx>\BepInEx\core"
```

`BelarusianLocalization.dll` і `be.json` кладуцца ў `BepInEx\plugins\BelarusianLocalization\`, шрыфты Open Sans — у `...\BelarusianLocalization\fonts\`.
</details>

<br>

### Ліцэнзіі

Пераклад — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), код плагіна — MIT ([LICENSE.md](LICENSE.md)). Тэрміналёгія абапіраецца на «[Дапаможнік для перакладчыкаў фэнтэзі](https://docs.google.com/document/d/1UXVF6uktrqd1EcK4CvzN9iXP7y7oxuxtvQg0EbRbygg/)» (вэрсія 0.4, CC BY-SA 4.0). Правапіс — «Беларускі клясычны правапіс. Збор правілаў» (2005), праверка — hunspell spell-be-tarask. У архіве: BepInEx, HarmonyX, MonoMod, Mono.Cecil (MIT), Unity Doorstop (LGPL-2.1), Open Sans (SIL OFL 1.1).

Гульня і арыгінальны тэкст © Studio Seufz / AMC Games. Неафіцыйны аматарскі праект. Аўтар перакладу — mashninski.
