<h1 align="center">Mateusz Dubak — IT, Automation & Windows Apps</h1>

<p align="center">
  <b>IT Support Specialist (Warsaw) · Microsoft 365 & Power Platform · Indie Windows software under the Dubak Tech name</b><br>
  I turn manual, repetitive IT work into automation, and the tools that worked well for me into apps other people can use.
</p>

<p align="center">
  <a href="https://dubak.tech"><img src="https://img.shields.io/badge/Website-dubak.tech-ff7a1a?style=for-the-badge"></a>
  <a href="https://pl.linkedin.com/in/mateusz-dubak-4aa1a413b"><img src="https://img.shields.io/badge/LinkedIn-Mateusz%20Dubak-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:mateusz@dubak.tech"><img src="https://img.shields.io/badge/Email-mateusz@dubak.tech-ea4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/C%23%20%2F%20WPF-512BD4?style=flat-square&logo=dotnet&logoColor=white">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img src="https://img.shields.io/badge/Rust%20%2B%20Tauri-000000?style=flat-square&logo=rust&logoColor=white">
  <img src="https://img.shields.io/badge/Microsoft%20365-D83B01?style=flat-square&logo=microsoftoffice&logoColor=white">
  <img src="https://img.shields.io/badge/SharePoint-038387?style=flat-square&logo=microsoftsharepoint&logoColor=white">
  <img src="https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black">
</p>

---

## About me

I work in IT support, where the day job is keeping people productive in Microsoft 365. The part I enjoy most is what happens behind it: noticing the task someone does by hand every week and replacing it with a script, a flow or a small app.

That started with PowerShell and Python for an office (SharePoint migrations, document mapping, reports, monitoring). Then it grew into **Dubak Tech**: Windows programs that I design, build, ship through installers or the Microsoft Store, and support myself. I build them with heavy use of AI coding assistants, and I own every decision about what goes in, how it is tested and what the user is told.

Two rules run through everything I make:

- **Nothing changes without the user seeing it first.** Every app shows a preview or a plan, asks for confirmation, keeps a log, and can undo.
- **Data stays on the user's machine.** No accounts, no cloud, no telemetry unless it is the whole point.

---

## Software I ship

| | Product | What it does | Tech | Links |
|---|---|---|---|---|
| 🏎️ | **Bolid** *(formerly RigCheck)* | Windows gaming PC checker and optimizer. Finds what slows games, shows a before/after preview of each fix, undoes any change in one click. FPS and stutter measurement, game-server ping, cleanup, startup manager, uninstaller with leftover scan. PL/EN. Free and open source. | `Rust` `Tauri` | [Repo](https://github.com/Racosti/Bolid) · [Download](https://github.com/Racosti/Bolid/releases/latest) · [Page](https://dubak.tech/bolid/) |
| 🗂️ | **DUBAK FileTools** | 13 tools for cleaning up a file share before a SharePoint / OneDrive migration: path-length checks, safe renames with plan, log and SHA256-verified undo, ZIP extraction (ZIP64, CP852), duplicates to quarantine, folder compare, integrity manifests. One `.exe`, no install, no admin rights. | `C#` `WPF` `.NET 4.8` | [Repo](https://github.com/Racosti/dubak-filetools) · [Download](https://github.com/Racosti/dubak-filetools/releases/latest) |
| 🔍 | **Lupa KSeF** | Readable invoices from Poland's national e-invoicing system (KSeF, FA(3) XML): print with QR code, bank-transfer files (Elixir-0, split payment), monthly package for the accountant, non-KSeF documents in the same archive. Offline. Free tier + one-time Pro licence. | `Go` | [Page](https://dubak.tech/lupa/) |
| 💰 | **Grosz** | Bank-statement analysis: categories, subscriptions, month-to-month comparison, an advisor. Everything stays on the computer. Published in the Microsoft Store; iOS / Android version (Capacitor) in progress. | `Go` `WebView2` `JS` | [Page](https://dubak.tech/grosz/) · [Microsoft Store](https://apps.microsoft.com/detail/9N8SQX2BC6SL) |
| 🌐 | **Websites for small businesses** | Fast static sites with PHP contact forms, legal pages, SEO basics and a built-in text editor so the owner can change content without me. | `HTML` `CSS` `JS` `PHP` | [dubak.tech](https://dubak.tech) |

What shipping these involved beyond the code: installers, Microsoft Store (MSIX) packaging, licence keys (Ed25519, Polar checkout), privacy policies, product pages with structured data, CI builds on GitHub Actions, and fixing what real testers found.

---

## IT automation samples (in this repo)

Genericized versions of work from IT support: same ideas, placeholder data. Each folder has its own README.

| # | Project | What it demonstrates | Tech |
|---|---------|----------------------|------|
| 1 | **[IT Automation Toolkit](./it-automation-toolkit)** | Scripts for AD reporting, file-owner auditing, printer and disk-space monitoring; Python utilities for parsing alert emails and cleaning CSVs. | `PowerShell` `Python` |
| 2 | **[M365 Administration Lab](./m365-administration-lab)** | Power Automate patterns (approvals with audit trail, email → list), Power Apps UX patterns, M365 naming and sharing governance. | `Power Automate` `Power Apps` |
| 3 | **[Power BI Dashboard Templates](./power-bi-dashboard-templates)** | Data models and DAX for printer/device monitoring and IT asset tracking. | `Power BI` `DAX` |
| 4 | **[Power Apps Starter Kits](./power-apps-starter-kits)** | Blueprints for equipment checkout and employee onboarding, with schemas and formulas. | `Power Apps` `SharePoint` |
| 5 | **[SharePoint Solutions](./sharepoint-solutions)** | PnP PowerShell to provision an asset-register list and bulk-import from CSV. | `PnP PowerShell` |
| 6 | **[Vibe Coding Projects](./vibe-coding-projects)** | Small AI-assisted apps, including a zero-dependency landing-page generator. | `HTML` `CSS` `JS` |

Run something:

```powershell
.\it-automation-toolkit\powershell\Get-ADUserReport.ps1 -OutputPath .\users.csv
```

```bash
python it-automation-toolkit/python/email_alert_parser.py --input ./samples --output alerts.json
```

---

## Skills

- **Microsoft 365 administration**: SharePoint Online, OneDrive, Exchange, Teams, permissions and governance
- **Migrations**: file shares to SharePoint / OneDrive, path and naming rules, integrity checks
- **Automation**: PowerShell (incl. PnP), Python, Power Automate
- **Power Platform & data**: Power Apps, Power BI (star schema, DAX), currently learning Microsoft Fabric
- **Desktop apps**: C#/WPF, Go + WebView2, Rust + Tauri; installers, MSIX, Microsoft Store
- **Product work**: release notes, testing on real hardware, licensing, product pages, PL/EN localization
- **AI-assisted development**: planning, reviewing and testing code written with AI tools

---

## Data & safety

- **No credentials**: real secrets and licence private keys never enter a repository.
- **No real data**: names, domains, servers and IPs in the samples are placeholders (`example.local`, `SERVER01`, `192.0.2.x`).
- **No client or employer information**: samples are genericized versions inspired by real work.

---

## Get in touch

Happy to talk about IT automation, SharePoint migrations, the Power Platform, or a small app or website for your business.

- 🌐 [dubak.tech](https://dubak.tech)
- 💼 [LinkedIn](https://pl.linkedin.com/in/mateusz-dubak-4aa1a413b)
- 📧 [mateusz@dubak.tech](mailto:mateusz@dubak.tech)

<p align="center"><sub>If one of the tools helped you, a ⭐ on its repo helps other people find it.</sub></p>
