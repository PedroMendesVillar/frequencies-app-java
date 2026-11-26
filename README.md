# 🔊 Frequencies App (Java)

A desktop Java application that converts text into Dual-Tone Multi-Frequency (DTMF-style) audio signals and decodes incoming sound frequencies back into text in real time using your microphone.

---

## ✨ Features

* **Text-to-Audio Transmission:** Encodes text characters into pairs of simultaneous sine-wave frequencies (`600 Hz–3200 Hz` for rows and `3500 Hz–6000 Hz` for columns) and plays them through your speakers.
* **Real-Time Audio Decoding:** Captures audio input via microphone and uses the **Goertzel algorithm** to detect target frequencies and reconstruct the original message.
* **Extended Character Table:** Supports uppercase letters (`A–Z`), numbers (`0–9`), punctuation, symbols, and accented characters (`Á`, `É`, `Í`, `Ó`, `Ú`, `Ã`, `Õ`, `Ç`, etc.), using `§` as an automatic End-of-File (EOF) transmission marker.
* **File Management:** Create, open, and save text messages directly from the interface (`File -> New / Open / Save`), with unsaved-changes prompts.
* **Customizable UI:**
  * **4 FlatLaf Themes:** Dark, Light, IntelliJ, and Darcula.
  * **8 Wallpapers:** Blue, Purple, Pink, Green, Yellow, Black Hole, SynthWave, and a mystery option.
  * **UI Scaling:** Switch between `1x`, `2x`, and `3x` window and font scaling.
  * **Microphone Selector:** Choose any available audio capture device on your system.
  * Persistent settings automatically saved to `config.properties`.

---

## 🛠️ Prerequisites & Dependencies

* **Java Development Kit (JDK):** Java 17 or higher (uses `instanceof` pattern matching and switch expressions).
* **FlatLaf (Flat Look and Feel):** Required for the modern Swing UI themes (`FlatDarkLaf`, `FlatLightLaf`, `FlatIntelliJLaf`, `FlatDarculaLaf`).

### Downloading FlatLaf
You must include the **FlatLaf** `.jar` library in your project's classpath (or add it via Maven/Gradle):

* **Direct JAR Download (Maven Central):** [Download FlatLaf JAR](https://repo1.maven.org/maven2/com/formdev/flatlaf/) *(choose the latest version folder and download `flatlaf-X.X.X.jar`)*
* **Official Website & Documentation:** [https://www.formdev.com/flatlaf/](https://www.formdev.com/flatlaf/)

If using **Maven**, add this dependency to your `pom.xml`:
```xml
<dependency>
    <groupId>com.formdev</groupId>
    <artifactId>flatlaf</artifactId>
    <version>3.5.4</version>
</dependency>
