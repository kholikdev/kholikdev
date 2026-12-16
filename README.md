<!-- ========================================================= -->
<!--  UNITY 6 EDITOR SCENE VIEWPORT (CLICK TO PLAY ON ITCH.IO) -->
<!-- ========================================================= -->
<div align="center">
  <a href="https://kholik.itch.io/">
    <img src="./assets/unity-header.svg" alt="Unity 6 Editor - Kholik Maulana" width="100%" />
  </a>
</div>

<br/>

<p align="center">
  <a href="https://kholik.itch.io/"><img src="https://img.shields.io/badge/▶_PLAY_MY_GAMES-ITCH.IO-2563EB?style=for-the-badge&logo=itch.io&logoColor=white" alt="Itch.io" /></a>
  <a href="https://kholik.my.id"><img src="https://img.shields.io/badge/PORTFOLIO-KHOLIK.MY.ID-1E1E1E?style=for-the-badge&logo=googlechrome&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://instagram.com/kholikdev"><img src="https://img.shields.io/badge/INSTAGRAM-@KHOLIKDEV-1E1E1E?style=for-the-badge&logo=instagram&logoColor=38BDF8" alt="Instagram" /></a>
  <a href="mailto:flasgold3@gmail.com"><img src="https://img.shields.io/badge/EMAIL-CONTACT_ME-1E1E1E?style=for-the-badge&logo=gmail&logoColor=38BDF8" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=kholikdev&label=SCENE+VIEWS&color=2563EB&style=for-the-badge" alt="Profile Views" />
</p>

---

### `Inspector` — `KholikMaulana.cs`

```csharp
using UnityEngine;

namespace KholikDev.Portfolio
{
    public class KholikMaulana : MonoBehaviour
    {
        [Header("Developer Identity")]
        public string Name = "Kholik Maulana";
        public string Role = "Independent Unity 3D Game Developer";
        public string Campus = "Informatika — ITSNU Pekalongan";
        public string PrimaryEngine = "Unity 6 (URP) + C#";

        [Header("Core Specialties")]
        public string[] Focus = {
            "Survival Horror & Anomaly Mechanics",
            "Physics-Driven Gameplay & Procedural IK",
            "3D Low-Poly Modeling, Sculpting & Rigging"
        };

        [Range(0, 100)] public int CoffeeLevel = 14;
        public bool OpenForCollab = true;

        void Update() => ShipCoolGames();
    }
}
```

Mahasiswa Teknik Informatika di **ITSNU Pekalongan** yang berfokus pada pengembangan game 3D menggunakan **Unity 6 (URP)** dan **C#**. Tertarik pada mekanik game *horror*, interaktivitas *player*, fisika & *procedural IK*, serta eksplorasi *3D modeling*, *sculpting*, dan *rigging* di **Blender**.

---

### `Game View` — Playable Mini-Games (Langsung di README!)

<table>
  <tr>
    <td width="50%" valign="top">
      <b>🕹️ Mini-Game 1: Room 03 Inspection (Horror Demo)</b>
      <br/><br/>
      <details>
        <summary><b>▶ [PLAY] Jam 02:14 WIB — Suara aneh di kamar kos...</b></summary>
        <br/>
        <blockquote>
          Lampu URP berkedip. Di depanmu ada <b>Lemari Kayu</b> yang terbuka sedikit, <b>PC</b> yang menyala sendiri, dan <b>Pintu Kamar</b>.
        </blockquote>
        <details>
          <summary>🔦 Cek Lemari Kayu</summary>
          <blockquote>
            Pintu lemari menutup sendiri dengan magnet! Kamu menemukan sticky note: <i>"Star repo ini kalau mau selamat."</i>
            <br/><b>🏆 ENDING 1/3: Curious Inspector</b>
          </blockquote>
        </details>
        <details>
          <summary>💻 Cek Layar PC</summary>
          <blockquote>
            Unity 6 terbuka dengan <code>99+ NullReferenceException</code>. Tiba-tiba muncul portal menuju game aslinya...
            <br/><b>🏆 ENDING 2/3: True Developer</b> — <a href="https://kholik.itch.io/">Mainkan di Itch.io ↗</a>
          </blockquote>
        </details>
        <details>
          <summary>🚪 Langsung Keluar Kamar</summary>
          <blockquote>
            Lorong kos ternyata looping tak berujung (Anomaly #08). Kamu balik lagi ke depan PC.
            <br/><b>🏆 ENDING 3/3: Infinite Loop</b>
          </blockquote>
        </details>
      </details>
    </td>
    <td width="50%" valign="top">
      <b>🐛 Mini-Game 2: Unity C# Bug Squasher</b>
      <br/><br/>
      <details>
        <summary><b>▶ [PLAY] Fix <code>NullReferenceException</code> ini!</b></summary>
        <br/>
        <pre><code>Rigidbody rb;
void Update() {
    rb.AddForce(Vector3.up * 5f); // CRASH!
}</code></pre>
        <details>
          <summary>A. Hapus script-nya saja</summary>
          <blockquote>❌ Player melayang ke dimensi lain. Build gagal!</blockquote>
        </details>
        <details>
          <summary>B. Tambah <code>rb = GetComponent<Rigidbody>();</code> di <code>Awake()</code></summary>
          <blockquote>✅ <b>COMPILED! 0 Errors, 0 Warnings!</b><br/>🏆 <b>ACHIEVEMENT UNLOCKED: Unity Debugger</b></blockquote>
        </details>
        <details>
          <summary>C. Restart Unity Editor 3 kali</summary>
          <blockquote>⚠️ Valid di dunia nyata, tapi bug-nya masih ada.</blockquote>
        </details>
      </details>
    </td>
  </tr>
</table>

---

### `Hierarchy` — Featured Projects

| Scene / Project | Engine & Stack | Highlights | Build & Status |
| :--- | :--- | :--- | :--- |
| **[Bapak Kos-ku Ternyata Seorang Boti!](https://kholik.itch.io/)** | `Unity 6 (URP)` `C#` `Blender` | 3D physics-rush inspection micro-game, dual-arm procedural stretchy IK, magnetic doors, multiple endings. | [![Play](https://img.shields.io/badge/▶_PLAY-ITCH.IO-2563EB?style=flat-square&logo=itch.io&logoColor=white)](https://kholik.itch.io/) |
| **3D Action-Delivery Game** | `Unity 6 (URP)` `C#` | Combat combo system, delivery logistics, lockdown zones, character skin & face-paint customization. | ![WIP](https://img.shields.io/badge/STATUS-IN_DEV-F59E0B?style=flat-square) |
| **First-Person 3D Horror Prototype** | `Unity` `C#` `Blender` | Physics-based object inspection, 3-slot inventory, interactive whiteboards, room-specific event triggers. | ![Prototype](https://img.shields.io/badge/STATUS-PROTOTYPE-38BDF8?style=flat-square) |

---

### `Project Assets` — Tech Stack, Skills & Education

<div align="center">
  <img src="https://skillicons.dev/icons?i=unity,cs,blender,visualstudio,godot,robloxstudio,ps,figma,git,github&theme=dark" alt="Core Game Dev Stack" />
</div>

<br/>

<details open>
<summary><b>▾ Technical Skills & Proficiency (Script)</b></summary>
<br/>

| Domain | Stack / Tools | Skill Meter |
| :--- | :--- | :--- |
| **Unity 3D & Gameplay Systems** | Unity 6 (URP), C#, Physics, Procedural IK | `█████████░` 90% |
| **3D Art & Animation Pipeline** | Blender (Low-Poly, Sculpting, UV, Rigging) | `████████░░` 80% |
| **Multi-Engine Prototyping** | Godot 4.x (GDScript), Roblox Studio (Luau) | `███████░░░` 75% |
| **Game UI / Visual Design** | Figma, Adobe Photoshop, HUD / Vector UI | `████████░░` 80% |

</details>

<details>
<summary><b>▾ Secondary Stack (Web & Scripting)</b></summary>
<br/>

![HTML5](https://img.shields.io/badge/HTML5-1E1E1E?style=for-the-badge&logo=html5&logoColor=38BDF8)
![CSS3](https://img.shields.io/badge/CSS3-1E1E1E?style=for-the-badge&logo=css3&logoColor=38BDF8)
![JavaScript](https://img.shields.io/badge/JavaScript-1E1E1E?style=for-the-badge&logo=javascript&logoColor=38BDF8)
![Python](https://img.shields.io/badge/Python-1E1E1E?style=for-the-badge&logo=python&logoColor=38BDF8)
![PHP](https://img.shields.io/badge/PHP-1E1E1E?style=for-the-badge&logo=php&logoColor=38BDF8)

</details>

<details>
<summary><b>▾ Education (Transform)</b></summary>
<br/>

* **2025 – Sekarang:** ITSNU Pekalongan — *Informatika*
* **2022 – 2025:** SMK Gondang Wonopringgo — *Teknik Komputer dan Jaringan (TKJ)*

</details>

---

### `Achievements` — Unlocked GitHub Trophies

<div align="center">
  <a href="https://github.com/kholikdev">
    <img src="https://github-profile-trophy.vercel.app/?username=kholikdev&theme=tokyonight&no-frame=true&no-bg=true&margin-w=10&column=6" alt="GitHub Trophies" />
  </a>
</div>

---

### `3D Viewport` — Isometric Contribution City

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kholikdev/kholikdev/output/profile-night-view.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kholikdev/kholikdev/output/profile-green-animate.svg" />
    <img alt="3D Contribution Graph" src="https://raw.githubusercontent.com/kholikdev/kholikdev/output/profile-night-view.svg" width="100%" />
  </picture>
</div>

---

### `Profiler & Analytics` — GitHub Telemetry

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=kholikdev&show_icons=true&bg_color=18181B&border_color=333740&title_color=38BDF8&text_color=E4E4E7&icon_color=38BDF8" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kholikdev&layout=compact&bg_color=18181B&border_color=333740&title_color=38BDF8&text_color=E4E4E7" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=kholikdev&background=18181B&border=333740&ring=38BDF8&fire=2563EB&currStreakLabel=38BDF8&sideLabels=E4E4E7&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=A1A1AA" alt="GitHub Streak" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=kholikdev&bg_color=18181B&color=A1A1AA&line=38BDF8&point=2563EB&area=true&area_color=2563EB&hide_border=false&custom_title=Unity%20Profiler%20—%20Commit%20Activity" alt="Commit Activity Graph" />
</div>

<br/>

<!-- Animated Contribution Snake -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kholikdev/kholikdev/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kholikdev/kholikdev/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/kholikdev/kholikdev/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>

---

### `Console` — Runtime Output Log

```text
 [INFO]  Scene 'KholikPortfolio.unity' loaded successfully (URP 60 FPS).
 [LOG]   Initializing Blender_Rig_IK.fbx & ProceduralArms.cs ... OK.
 [WARN]  CoffeeLevel is at 14%. Consider refilling before baking lightmaps.
 [ERR]   NullReferenceException: 'SleepSchedule' not found in current context.
 [INFO]  Tip: Click the Unity 6 Play Button at the top to try my games on itch.io!
```

<!-- Animated Footer Wave -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:121216,50:1E3A8A,100:2563EB&height=110§ion=footer&text=Built%20in%20Play%20Mode%20%E2%80%A2%20kholikdev&fontSize=16&fontColor=E4E4E7&animation=twinkling&fontAlignY=70" width="100%" />
</div>
