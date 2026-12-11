# Hi, I'm Raul 👋

First Line IT Support Analyst in London, with a BSc (Hons) in Computer Science. At work I look after Microsoft 365, Active Directory, devices, Wi-Fi and the hotel networks. Outside work I build and host my own web applications, which is how I learn what really happens behind the problems I support.

---

## Featured projects

### Northfolio · personal investment tracker
*Personal project, source code private*

A web application I designed, built and run myself to track my investments across several brokers and currencies. It keeps a full ledger of trades, deposits and dividends, and works out returns, dividend forecasts and risk.

**What I built and run**
- **Frontend:** React and Vite, with dark and light themes in English and Spanish.
- **Backend:** Python and FastAPI with JWT sign-in, account lockout and password reset by email.
- **Database:** PostgreSQL with numbered SQL migrations.
- **Server:** a Linux server that I manage myself, with Nginx as reverse proxy, HTTPS certificates from Certbot and the API running as a systemd service.
- **Scheduled jobs:** a systemd timer updates prices every hour from public market data.
- **Backups:** the database is backed up every night and kept for 14 days.
- **Deployments:** every change goes through a pull request.

```text
React ──HTTPS──► Nginx ─► FastAPI (Linux, systemd) ──► PostgreSQL
                                        │
                                        └─ hourly price job (systemd timer)
```

### Mapping IT · IT asset and network mapping
*Private, built for my employer's IT team with their knowledge*

A web application that shows where every device and rack sits on real floor plans, with IP and MAC addresses, VLANs and warranty dates.

- Printable QR labels for every device, role-based access, an audit trail and Excel export.
- Imports from asset management tools and network discovery.
- Built with React, TypeScript, Python (FastAPI), PostgreSQL and Docker, with automated tests and a recovery runbook.

---

## Other public projects

Data projects from my Computer Science degree:

- [Housing Affordability in London 2010–2025](https://github.com/raulcimpe/Housing-Affordability-London-2010-2025-)
- [Streamlit Quality Dashboard (LightGBM)](https://github.com/raulcimpe/Streamlit-Quality-Dashboard-LightGBM-)
- [Big Data Smart Home (SQL and Tableau)](https://github.com/raulcimpe/Big-Data-Smart-Home-SQL-Tableau-)

---

## Tools I work with

- **IT support:** Microsoft 365, Exchange Online, Active Directory, Entra ID, Azure, AirWatch, Apple Business Manager, Ruckus, Check Point VPN, FreshService, ServiceNow
- **Building:** Python, PowerShell, SQL, React, FastAPI, PostgreSQL, Docker, Linux, Nginx, Git

---

📫 [LinkedIn](https://linkedin.com/in/raul-cimpean)
