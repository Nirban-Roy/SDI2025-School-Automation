<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:11998e,100:38ef7d&height=180&section=header&text=School%20Automation&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Classroom%20monitoring%20and%20control&descAlignY=58" alt="School Automation" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**[🚀 Live demo](https://nirban-roy.github.io/SDI2025-School-Automation/)**

</div>

A smart-classroom dashboard concept for Gaudium School Automation.

> Falls back to demo data when no live data is available; energy totals are sample values.

## ✨ Features

| | |
|---|---|
| 🛠️ **Condition monitoring** | AC, fan and solar panel status per classroom |
| 🌡️ **Environment** | Temperature, humidity, CO, pressure and altitude |
| 🪟 **Window control** | Adjust glass opacity and shading |
| 🔔 **Alerts** | Classrooms needing attention |
| ⚡ **Energy view** | Solar and piezoelectric totals |

## 📄 Reports

- [Project report](Project_Report.docx) (Word)
- [Appendix report](Appendix_Report.docx) (Word)

## 🔄 How it works

```mermaid
flowchart LR
    A(["Classroom sensors"]):::input --> B["MQTT"]:::process
    B --> C["Dashboard"]:::process
    C --> D[/"Alerts"/]:::output
    C --> E[/"Window control"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/SDI2025-School-Automation.git
```

Then open `index.html` in a web browser.

## 🗂️ Directory structure

```text
SDI2025-School-Automation/
├── Project_Report.docx
├── Appendix_Report.docx
├── index.html
├── logo-left.png
├── logo-right.png
└── styles.css
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
