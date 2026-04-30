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

The signed v0.2.0 build uses Ollama. Run the sandbox from this repository to try the hosted API providers.

1. Choose a provider under **Settings → Tools → Crash2Test**. For local analysis, start [Ollama](https://ollama.com/) and run `ollama pull mistral`.
2. Download the signed ZIP from [GitHub Releases](https://github.com/alexandrbiktimirov/Crash2Test/releases/latest) and [install it from disk](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk), or run `./gradlew runIde` (Windows PowerShell: `.\gradlew.bat runIde`) to launch a sandbox with the plugin installed. Open the Java or Kotlin project that produced the trace.
3. Open the **Crash2Test** tool window, paste the trace, and click **Analyze**. Read the summary, open a linked source frame, and use the suggested scenario to write or adapt a test.

## AI Provider Setup

Open **Settings > Tools > Crash2Test** to choose Ollama, OpenAI, Anthropic (Claude), xAI (Grok), Google Gemini, DeepSeek, Groq, OpenRouter, or a custom OpenAI-compatible API. Set the base URL (including the API version), model ID, and API key. Keys are stored in the IDE password store, outside the settings XML. Model IDs are editable so you can use models available to your account. Custom compatible endpoints can omit the API key for local servers such as LM Studio.

Ollama remains the default:

- Default URL: `http://localhost:11434`
- Recommended model: `mistral`

If Ollama is not running, the plugin still parses the stack trace and shows a useful fallback view.

## Development

Use JDK 21 and the included Gradle wrapper. The sandbox targets IntelliJ IDEA 2026.1.1.

| Command | Result |
| --- | --- |
| `./gradlew check` | Runs the test suite and enforces 80% coverage. |
| `./gradlew runIde` | Opens the IntelliJ IDEA sandbox with Crash2Test installed. |
| `./gradlew buildPlugin` | Builds a ZIP in `build/distributions` for [installation from disk](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk). |

On Windows PowerShell, use `.\gradlew.bat` in place of `./gradlew`.

[MIT license](LICENSE)
