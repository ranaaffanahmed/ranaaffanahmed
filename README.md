<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/profile-banner-dark.svg">
  <img src="images/profile-banner-light.svg" width="100%" alt="Affan Ahmed. I build Android apps and web systems. My degree as a commit graph with three project branches: Online Quiz System, My Weather and QuickScan. A flame marks FireShield, my final year project, before graduating in 2027.">
</picture>

I'm a software engineering student at The University of Lahore. I work on both sides of an app: the screens people touch, and the servers and databases behind them.

**[Portfolio](https://ranaaffanahmed.github.io)** &nbsp;&nbsp; **[Blog](https://afterthelab.dev)** &nbsp;&nbsp; **[LinkedIn](https://www.linkedin.com/in/r-affanahmed/)**

## Projects

### FireShield, my final year project

A fire warning system that combines cameras with physical sensors. A YOLO vision model looks for fire and smoke in live video, while an ESP32-S3 board checks gas, heat, humidity and flame. The board decides on an alarm by itself, so a local warning doesn't depend on the network.

A web dashboard records each incident and sends alerts. The main parts are built, and I'm now testing the hardware and the vision model. It's a student prototype, not a replacement for approved fire alarms.

`Python` `YOLO` `Flask` `MySQL` `ESP32-S3` `TinyML`

**The Android app** turns a phone into another fire detector:

- **Checks on the phone:** the same YOLO model runs in the app, so a mounted phone can watch a room.
- **Fewer false alarms:** one frame isn't enough. The camera must see fire or smoke several times within a few seconds.
- **Risk score:** combines the camera with live sensor readings, and shows the reasons for the score.
- **Clear warnings:** a siren, a notification and a spoken message in English or Urdu.
- **Connected to FireShield:** the app can send its alarm to the server, which alerts the sensor boards too.

`Java` `CameraX` `ONNX Runtime` `Firebase`

### [Online Quiz System](https://ranaaffanahmed.github.io/online-quiz-system.html)

A web app where teachers write timed quizzes, students take them, and scores are worked out automatically. Admins, teachers and students each see their own pages, and the correct answers are left out of the quiz page a student opens.

`Python` `FastAPI` `MySQL` `JavaScript`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://ranaaffanahmed.github.io/my-weather.html">My Weather</a></h3>
      <p>An Android app that explains the forecast in plain words and tells you the best hours to run, play cricket or dry laundry.</p>
      <p><code>Java</code> <code>OpenWeather</code> <code>Open-Meteo</code></p>
      <img src="images/weather-clear.webp" width="48%" alt="My Weather showing a clear sky"> <img src="images/weather-rain.webp" width="48%" alt="My Weather showing rain with an umbrella warning">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://ranaaffanahmed.github.io/quickscan.html">QuickScan</a></h3>
      <p>An Android QR and barcode scanner that shows where a link really goes and warns about suspicious ones before you open them.</p>
      <p><code>Java</code> <code>CameraX</code> <code>ML Kit</code> <code>Room</code></p>
      <img src="images/quickscan-link.webp" width="48%" alt="QuickScan warning about a suspicious link"> <img src="images/quickscan-create.webp" width="48%" alt="QuickScan after creating a QR code">
    </td>
  </tr>
</table>

## From my blog

I write [After the Lab](https://afterthelab.dev), a blog that explains programming to students with code you can run.

- [Why a student can submit the same quiz twice](https://afterthelab.dev/posts/stop-double-quiz-submissions)
- [How an AI agent works, in one small Python program](https://afterthelab.dev/posts/how-an-ai-agent-works)
- [Keep your API key out of Git in an Android project](https://afterthelab.dev/posts/android-api-key-git)

## What I use

- **Web pages:** HTML, CSS, JavaScript
- **Servers and data:** Python, FastAPI, Laravel, MySQL
- **Android:** Java, Android Studio

## Work with me

Have an internship or a project in mind? [Message me on LinkedIn](https://www.linkedin.com/in/r-affanahmed/).
