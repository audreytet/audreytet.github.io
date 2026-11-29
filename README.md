# Audrey Tetteh — portfolio

Live at **https://audreytet.github.io/**

Biomedical engineer and healthcare data analyst. The site collects my healthcare analytics case studies (SQL, Power BI, Tableau, Excel, Python), biomedical engineering projects, experience and contact details.

## Project repositories

- [VitalLink telehealth SLA dashboard](https://github.com/audreytet/vitalink) (Tableau)
- [Healthcare claims denials and revenue recovery](https://github.com/audreytet/hca-claims-denial-analysis) (Excel, Power BI, team project)
- [30-day hospital readmissions](https://github.com/audreytet/readmission-sql-analysis) (PostgreSQL)
- [Skin cancer risk intelligence](https://github.com/audreytet/skin-cancer-sql-analysis) (PostgreSQL)
- [Bed demand and staffing alignment](https://github.com/audreytet/horizon-bed-demand-dashboard) (dashboards)
- [CareLink cost and utilization analytics](https://github.com/audreytet/carelink-cost-analytics) (Tableau)
- [Global HIV trends and treatment effectiveness](https://github.com/audreytet/Hivproject) (Power BI)
- [PrimeHealth ER dashboard](https://github.com/audreytet/primehealth-er-dashboard) (Excel, web)
- [Crestview patient and revenue dashboard](https://github.com/audreytet/crestview-medical-dashboard) (Excel, web)
- [Green Valley treatment outcomes capstone](https://github.com/audreytet/greenvalley-medical-dashboard) (Excel)
- [PostPal postpartum depression screening app](https://github.com/audreytet/postpartumpal)

## Updating the site

The page is generated from `index.html` in the parent Portfolio folder:

```bash
cd ~/Documents/Portfolio && python3 build_site.py
cd site && git add -A && git commit -m "Update portfolio" && git push
```
