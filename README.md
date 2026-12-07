# Utanabi

歌学び (うたなび): learn Japanese through song lyrics. Use it in your browser at [utanabi.com](https://utanabi.com), or
install it from here.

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

Word meanings come from [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html), by the Electronic Dictionary Research
and Development Group, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The releases here are published by Utanabi's release workflow, one for every change to the app.
