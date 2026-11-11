<h1 align="center">Copa — Angular + .NET (Exam Project)</h1>

<p align="center">
  Full-stack "Copa" (World Cup) application built for a practical exam: an <b>Angular</b>
  frontend consuming a <b>C# / .NET</b> REST API with Entity Framework migrations.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white" alt="Angular">
  <img src="https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#">
</p>

> 🖥️ Add a screenshot of the running app here (e.g. `images/screenshot.png`).

## 🚀 How to run
**API (`API_Copa`)**
```bash
cd API_Copa
dotnet restore && dotnet ef database update && dotnet run
```
**Frontend (`FRONT_Copa`)**
```bash
cd FRONT_Copa
npm install
ng serve        # open http://localhost:4200
```

## 📁 Structure
```
ProvaAngular/
├── API_Copa/     # C# / .NET REST API (Models, Migrations, Tests)
└── FRONT_Copa/   # Angular frontend
```

---
<p align="center"><a href="https://www.linkedin.com/in/lucasoalima/">LinkedIn</a> &middot; <a href="https://github.com/lucasoalima">GitHub</a></p>
