<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.png">
    <img src="assets/wordmark-light.png" alt="Utanabi 歌那火" width="216">
  </picture>
</h1>

<p align="center"><strong>Learn Japanese through the songs you love.</strong><br>
Sing along. Tap a word. Learn it for good.</p>

<p align="center">
  <a href="https://utanabi.com">utanabi.com</a> ·
  <a href="https://www.jpknoll.com/utanabi">About Utanabi</a> ·
  <a href="https://github.com/JasonPKnoll/utanabi-releases/releases/latest">Latest release</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/song-desktop-dark.png">
    <img src="images/song-desktop-light.png" alt="A song on the desktop: each line with furigana and a meaning under every word, the sung line lit" width="800">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/song-phone-dark.png">
    <img src="images/song-phone-light.png" alt="A song on a phone, read along as it plays" width="250">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/word-phone-dark.png">
    <img src="images/word-phone-light.png" alt="A word tapped on a phone: its meaning, how it's conjugated, and example sentences" width="250">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/session-phone-dark.png">
    <img src="images/session-phone-light.png" alt="Learning a song line by line on a phone: a new line and its new words" width="250">
  </picture>
</p>

<p align="center"><sub>The lyrics shown are made up for these pictures.</sub></p>

## What it does

- **Read along as the song plays.** The sung line lights up, with furigana over the kanji.
- **Tap any word for its meaning.** Its reading, its dictionary form, and the grammar it carries.
- **Learn a few lines at a time.** Short sessions of the words and lines you're learning.
- **Every word you've met, in one place.** Searched, sorted, and reviewed when it's due.

Use it in your browser at [utanabi.com](https://utanabi.com), or take it with you: Mac, Windows, Linux, Android, and
iPhone.

## Install

Every [release](https://github.com/JasonPKnoll/utanabi-releases/releases/latest) has Utanabi for each platform, with
the dictionary built in, and each file's SHA-256 beside it. The apps update themselves from Settings › Updates.

- **Windows:** run `Utanabi-<version>-windows-x64-setup.exe`.
- **Mac:** with Homebrew,

  ```sh
  brew tap jasonpknoll/utanabi
  brew trust jasonpknoll/utanabi
  brew install --cask jasonpknoll/utanabi/utanabi
  ```

  or in Terminal,

  ```sh
  curl -fsSL https://github.com/JasonPKnoll/utanabi-releases/releases/latest/download/install.sh | sh
  ```

  or download `Utanabi-<version>-macos.zip`.
- **Linux:** the AppImage, or the `.deb` or `.rpm` package.
- **Android:** install `Utanabi-<version>-android.apk` (experimental).
- **iPhone:** open [utanabi.com](https://utanabi.com) in Safari, then Share › Add to Home Screen.
- **Your own server:**

  ```sh
  docker run -p 8080:8080 -v utanabi:/data -e UTANABI_SIGNUP_CODE=choose-a-long-code ghcr.io/jasonpknoll/utanabi
  ```

  or the `utanabi-server` file from the release.

## Credits

Meanings from [JMdict](https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project)
([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)) · Sentences from [Tatoeba](https://tatoeba.org)
([CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/)) · Typefaces under the
[SIL Open Font License](https://openfontlicense.org). The full credits are in the app, under About › Sources.

The releases here are published by Utanabi's release workflow.
