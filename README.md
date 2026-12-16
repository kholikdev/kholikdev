<!-- ========================================================= -->
<!--  UNITY 6 EDITOR SCENE VIEWPORT (CLICK TO PLAY ON ITCH.IO) -->
<!-- ========================================================= -->
<div align="center">
  <a href="https://kholik.itch.io/">
    <img src="./assets/unity-header.svg" alt="Unity 6 Editor - Kholik Maulana" width="100%" />
  </a>
</div>

<div align="center">
  <a href="https://kholik.my.id">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2600&pause=850&color=38BDF8¢er=true&vCenter=true&width=680&lines=Unity+6+Game+Developer+(URP+%2F+C%23);3D+Generalist+%26+Procedural+IK+Animator;Building+Horror%2C+Physics+%26+Action+Games;Status%3A+Play+Mode+Active+%E2%80%94+60+FPS" alt="Typing SVG" />
  </a>
</div>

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
