   <div align="center">
     <img src="https://capsule-render.vercel.app/api?type=waving&color=0:040711,100:0284c7&height=210&section=header&text=Md%20Jahidul%20Islam%20Shihab&fontSize=36&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Final-Year%20CSE%20@%20BUBT%20|%20CV%20•%20Federated%20ML%20•%20Blockchain%20•%20Full-Stack&descAlignY=62&descSize=15" width="100%" />

     <br/>

     [![Portfolio](https://img.shields.io/badge/🌐_Live_3D_Portfolio-38bdf8?style=for-the-badge&logoColor=040711)](https://jahidulsh.github.io)
     [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jahidulislamshihab)
     [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shihab2004s@gmail.com)
   </div>

   ---

   ### 🔬 Capstone & Research
   - **[BMRev: Body Movement Recognition & Evaluation Framework](https://github.com/Jahidulsh/bmrev-capstone-framework)** — Final-year CSE capstone combining OpenCV, YOLOv11-Pose, and MediaPipe (33 landmarks) for real-time posture analysis.
   - **[Malware-Image Packing Sensitivity](https://github.com/Jahidulsh/malware-image-packing-sensitivity)** — Cross-architecture deep learning evaluation of binary packing effects on malware classifiers.
   - **Ongoing Research:** Privacy-Preserving Federated Learning & Deep Learning Architecture Robustness.

   ---

   ### 🚀 Featured Engineering Projects

   | Project | Stack | Overview |
   | :--- | :--- | :--- |
   | **[Fake Product Detector](https://github.com/Jahidulsh/fake-product-detector-blockchain)** | `Solidity` `Python` `LaTeX` | Blockchain anti-counterfeit system with smart contracts, clone-attack simulations, and research report. |
   | **[QR Attendance & Certificate System](https://github.com/Jahidulsh/qr-attendance-certificate-system)** | `Python` `Flask` `SQLite` | Full-stack web app for real-time QR attendance, quizzes, and automated PDF certificates. |
   | **[GoBuddy (SDP-300)](https://github.com/Jahidulsh/Gobuddy)** | `Flutter` `Python` `Firebase` | Cross-platform mobile app with a Python backend and Firebase integration. |
   | **[The Game Hive (SDP-200)](https://github.com/Jahidulsh/the-game-hive)** | `Python` `JSON` | Multi-game desktop hub featuring 5 classic games, leaderboards, and player stats. |
   | **[SmartBill](https://github.com/Jahidulsh/Super-Market-System)** | `Java` `OOP` | Console-based supermarket billing, dynamic discounts, and persistent inventory management. |

   ---

   ### 🛠️ Tech Stack

   <div align="center">
     <img src="https://skillicons.dev/icons?i=python,solidity,java,js,dart,flutter,flask,firebase,sqlite,opencv,latex,git,linux&theme=dark" alt="Tech Stack" />
   </div>
   '@ | Set-Content -Path "README.md" -Encoding UTF8

   git add README.md
   git commit -m "Update Profile README with BMRev Capstone and live 3D portfolio"
   git push -u origin HEAD
   Write-Host "`nGitHub Profile README is 100% complete!" -ForegroundColor Green
# ==========================================================
# 1. UPDATE GITHUB SIDEBAR (BIO, LOCATION & PORTFOLIO LINK)
# ==========================================================
gh api -X PATCH /user `
  -f name="Md Jahidul Islam Shihab" `
  -f bio="Final-Year CSE @ BUBT | Computer Vision, Federated & Deep Learning Researcher | Blockchain (Solidity) & Full-Stack Developer" `
  -f company="Bangladesh University of Business and Technology (BUBT)" `
  -f location="Dhaka, Bangladesh" `
  -f blog="https://jahidulsh.github.io" | Out-Null

# ==========================================================
# 2. UPGRADE PROFILE README (Jahidulsh/Jahidulsh)
# ==========================================================
$pDir = "$env:TEMP\Jahidulsh_pro_upgrade"
if (Test-Path $pDir) { Remove-Item -Recurse -Force $pDir }
gh repo clone Jahidulsh/Jahidulsh $pDir
Set-Location $pDir

@'
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:040711,50:0f172a,100:0284c7&height=200&section=header&text=Md%20Jahidul%20Islam%20Shihab&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Final-Year%20CSE%20Undergraduate%20%40%20BUBT%20%E2%80%A2%20Dhaka%2C%20Bangladesh&descAlignY=63&descSize=15" width="100%" />

  <a href="https://jahidulsh.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=680&lines=Computer+Vision+%26+Deep+Learning+Researcher;Privacy-Preserving+Federated+Learning+Explorer;Blockchain+(Solidity)+%26+Full-Stack+Developer" alt="Typing SVG" />
  </a>

  <br/>

  [![Live 3D Portfolio](https://img.shields.io/badge/🌐_Live_3D_Portfolio-38bdf8?style=for-the-badge&logoColor=040711)](https://jahidulsh.github.io)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jahidulislamshihab)
  [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shihab2004s@gmail.com)
</div>

---

### 🔬 Capstone & Research Focus

- 🏆 **[BMRev: Body Movement Recognition & Evaluation Framework](https://github.com/Jahidulsh/bmrev-capstone-framework)** *(Final-Year Capstone)* — Markerless single-camera pose evaluation combining **OpenCV**, **YOLOv11-Pose**, and **MediaPipe (33 landmarks)** for real-time joint-angle analysis and posture feedback.
- 🛡️ **[Malware-Image Packing Sensitivity](https://github.com/Jahidulsh/malware-image-packing-sensitivity)** *(Completed)* — Cross-architecture deep learning benchmark measuring how binary packing degrades malware-image classifiers.
- 🧠 **Ongoing Research:** Privacy-preserving **Federated Learning** (non-IID aggregation) and **Deep Learning** architecture robustness.

---

### 🚀 Featured Engineering Projects

| Project | Tech Stack | Overview |
| :--- | :--- | :--- |
| **[Fake Product Detector](https://github.com/Jahidulsh/fake-product-detector-blockchain)** | `Solidity` `Python` `LaTeX` | Decentralized anti-counterfeit system with Ethereum smart contracts, clone-attack simulations, gas benchmarks, and research report. |
| **[QR Attendance & Certificate System](https://github.com/Jahidulsh/qr-attendance-certificate-system)** | `Python` `Flask` `SQLite` | Full-stack web platform for real-time QR student attendance, interactive quizzes, and automated PDF certificate generation. |
| **[GoBuddy (SDP-300)](https://github.com/Jahidulsh/Gobuddy)** | `Flutter` `Python` `Firebase` | Cross-platform mobile application backed by a Python backend and Firebase real-time services. |
| **[The Game Hive (SDP-200)](https://github.com/Jahidulsh/the-game-hive)** | `Python` `JSON` | Multi-game desktop hub bundling 5 classic games with unified leaderboards and player statistics. |
| **[SmartBill](https://github.com/Jahidulsh/Super-Market-System)** | `Java` `OOP` | Object-oriented supermarket billing, dynamic customer discounts, and persistent file-based inventory management. |

---

### 🛠️ Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,solidity,java,js,dart,flutter,flask,firebase,sqlite,opencv,pytorch,latex,git,linux&theme=dark" alt="Tech Stack" />
</div>

---

### 📊 GitHub Analytics

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Jahidulsh&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jahidulsh&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" />
</div>
