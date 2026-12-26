<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/moving-banner-dark.svg">
  <img src="images/moving-banner-light.svg" width="100%" alt="Affan Ahmed. I build Android apps and web systems. My degree as a commit graph with four project branches: Online Quiz System, AI Based Fire and Smoke Detection, My Weather and QuickScan. A flame marks FireShield, my final year project, before graduating in 2027. Below are screens from three Android apps: My Weather, QuickScan and AI Based Fire and Smoke Detection.">
</picture>

I'm a software engineering student at The University of Lahore. I work on both sides of an app: the screens people touch, and the servers and databases behind them.

**[Portfolio](https://ranaaffanahmed.github.io)** &nbsp;&nbsp; **[Blog](https://afterthelab.dev)** &nbsp;&nbsp; **[LinkedIn](https://www.linkedin.com/in/r-affanahmed/)**

## Projects

### FireShield, my final year project

A fire warning system that combines cameras with physical sensors. A YOLO vision model looks for fire and smoke in live video, while an ESP32-S3 board checks gas, heat, humidity and flame. The board decides on an alarm by itself, so a local warning doesn't depend on the network.

A web dashboard records each incident and sends alerts. The main parts are built, and I'm now testing the hardware and the vision model. It's a student prototype, not a replacement for approved fire alarms.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/fireshield-smoke-dark.svg">
  <img src="images/fireshield-smoke-light.svg" width="100%" alt="FireShield hardware: gas, heat, humidity and flame sensors send readings to an ESP32-S3 board. When the board confirms a fire, it sounds the siren and the web dashboard shows an alert. A camera also sends live video to a YOLO model, which marks fire and smoke and reports them to the dashboard.">
</picture>

`Python` `YOLO` `Flask` `MySQL` `ESP32-S3` `TinyML`

### [Online Quiz System](https://ranaaffanahmed.github.io/online-quiz-system.html)

A web app where teachers write timed quizzes, students take them, and scores are worked out automatically. Admins, teachers and students each see their own pages, and the correct answers are left out of the quiz page a student opens.

`Python` `FastAPI` `MySQL` `JavaScript`

### My Android apps

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="images/app-my-weather.webp" width="100%" alt="My Weather showing rain with an umbrella warning">
      <h4><a href="https://ranaaffanahmed.github.io/my-weather.html">My Weather</a></h4>
      <p>Explains the forecast in plain words and tells you the best hours to run, play cricket or dry laundry.</p>
      <p><code>Java</code> <code>OpenWeather</code> <code>Open-Meteo</code></p>
    </td>
    <td width="33%" valign="top">
      <img src="images/app-quickscan.webp" width="100%" alt="QuickScan after creating a QR code">
      <h4><a href="https://ranaaffanahmed.github.io/quickscan.html">QuickScan</a></h4>
      <p>Scans QR codes and barcodes, shows where a link really goes and warns about suspicious ones.</p>
      <p><code>Java</code> <code>CameraX</code> <code>ML Kit</code> <code>Room</code></p>
    </td>
    <td width="33%" valign="top">
      <img src="images/app-fire-detection.webp" width="100%" alt="The fire detection app showing its evacuation steps">
      <h4>AI Based Fire and Smoke Detection</h4>
      <p>Finds fire and smoke with the phone's camera, warns people and shows how to leave safely.</p>
      <p><code>Java</code> <code>CameraX</code> <code>ONNX Runtime</code> <code>Firebase</code></p>
    </td>
  </tr>
</table>

**More about AI Based Fire and Smoke Detection**

- **Works on the phone:** a YOLO model runs inside the app, so a mounted phone can watch a room.
- **Fewer false alarms:** one frame isn't enough. The camera must see fire or smoke several times within a few seconds.
- **Risk score:** rates the danger from 0 to 100 and shows the reasons.
- **Clear warnings:** a siren, a notification and a spoken message in English or Urdu.

## From my blog

I write [After the Lab](https://afterthelab.dev), a blog that explains programming to students with code you can run.

- [Why a student can submit the same quiz twice](https://afterthelab.dev/posts/stop-double-quiz-submissions)
- [How an AI agent works, in one small Python program](https://afterthelab.dev/posts/how-an-ai-agent-works)
- [Keep your API key out of Git in an Android project](https://afterthelab.dev/posts/android-api-key-git)

## What I use

- **Programming:** C, C++, Python, Java, HTML, CSS, JavaScript
- **Web pages:** HTML, CSS, JavaScript
- **Servers and data:** Python, FastAPI, Flask, Laravel, MySQL
- **Android:** Java, Android Studio

## Work with me

Have an internship or a project in mind? [Message me on LinkedIn](https://www.linkedin.com/in/r-affanahmed/).

---

© 2026 Affan Ahmed. All rights reserved. Please don’t copy the text, pictures or design without asking me first.
