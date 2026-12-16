# AudioBooks

A small Android app for listening to audiobooks made of MP3 files.

- **Upload AudioBook**: pick a ZIP file with MP3s in it. Each MP3 becomes a chapter, in
  natural order (chapter 2 comes before chapter 10).
- **AudioBooks** lists your books; **Continue listening** shows the ones you have started.
- The player shows the cover (a picture in the ZIP, or the art inside the MP3), a play
  button, a bar for the whole book, and buttons for the previous and next chapter.
- Chapters play one after another, also with the screen off. Your place is saved.

Download the APK from the [Releases](../../releases) page.

## Building

`gradle assembleRelease` (needs the Android SDK and JDK 17). Release builds are signed only
when the `signing.*` values are set in `local.properties` (see `local.properties.example`).
