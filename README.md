<img src="src/main/resources/META-INF/pluginIcon.svg" alt="" align="right" width="72">

# Crash2Test

**A stack trace tells you where the crash happened. Crash2Test helps you decide what to test.**

Paste a Java or Kotlin stack trace into IntelliJ IDEA. Crash2Test highlights the likely cause, links to relevant lines in your project, and suggests a regression test for the input that triggered the crash.

[Download v0.2.0](https://github.com/alexandrbiktimirov/Crash2Test/releases/tag/v0.2.0) · [See an example](#example-a-blank-discount-crashes-an-order-import) · [Try it in IntelliJ](#try-it-in-intellij) · [Build and test](#development)

## Example: a blank discount crashes an order import

A CSV row ends in a comma because its discount field is optional. The importer tries to parse the blank field and throws:

```text
java.lang.NumberFormatException: For input string: ""
    at demo.OrderImporter.parseOrder(OrderImporter.java:10)
    at demo.DemoApplication.main(DemoApplication.java:17)
```

| In Crash2Test | What to do next |
| --- | --- |
| **Likely cause** | Check why an empty string reaches `Integer.parseInt`. |
| **Source link** | Open the resolved frame at `OrderImporter.java:10`. |
| **Regression test idea** | Pass `"A-1042,"` to the parser and assert that the discount is `0`. Run the test before and after the fix. |

## Try it in IntelliJ

1. Start [Ollama](https://ollama.com/) locally and download the [Mistral model](https://ollama.com/library/mistral) with `ollama pull mistral`. Crash2Test uses `http://localhost:11434` by default.
2. Download the signed ZIP from [GitHub Releases](https://github.com/alexandrbiktimirov/Crash2Test/releases/latest) and [install it from disk](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk), or run `./gradlew runIde` (Windows PowerShell: `.\gradlew.bat runIde`) to launch a sandbox with the plugin installed. Open the Java or Kotlin project that produced the trace.
3. Open the **Crash2Test** tool window, paste the trace, and click **Analyze**. Read the summary, open a linked source frame, and use the suggested scenario to write or adapt a test.

**Analysis runs locally.** Ollama processes the stack trace and relevant source snippets on your machine. If Ollama is unavailable, Crash2Test still parses the trace and shows the frames it can resolve.

Change the local **Ollama URL** and **Model name** under **Settings → Tools → Crash2Test**.

## Development

Use JDK 21 and the included Gradle wrapper. The sandbox targets IntelliJ IDEA 2026.1.1.

| Command | Result |
| --- | --- |
| `./gradlew check` | Runs the test suite and enforces 80% coverage. |
| `./gradlew runIde` | Opens the IntelliJ IDEA sandbox with Crash2Test installed. |
| `./gradlew buildPlugin` | Builds a ZIP in `build/distributions` for [installation from disk](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk). |

On Windows PowerShell, use `.\gradlew.bat` in place of `./gradlew`.

[MIT license](LICENSE)
