# Construction Industry Research Skill
**Version:** 1.0  
**Created:** March 15, 2026  
**Location:** Edmonton, Alberta, Canada  
**Updatable:** Yes - append new findings to relevant sections

---

## Skill Description

This skill enables an AI agent to conduct comprehensive research on construction industry companies, personnel, and job markets in specific geographic regions. It specializes in:

1. **Company Intelligence** - Identifying general contractors, their specialties, and contact information
2. **Personnel Discovery** - Finding construction managers, project managers, and related roles via LinkedIn and public sources
3. **Job Market Analysis** - Tracking hiring trends, salary ranges, and open positions
4. **Candidate Profiling** - Building structured databases of professionals with roles, companies, and credentials

---

## Research Methodology

### Phase 1: Company Discovery
```
Search Queries to Use:
- "[Company Name] [City] office construction managers"
- "general contractors [City] hiring project managers"
- "construction companies [City] LinkedIn"
- "[Company] project manager jobs [City] 2026"

Key Sources:
- Company websites (About Us, Team, Careers pages)
- LinkedIn company pages
- Job boards (Job Bank, Glassdoor, Indeed, Workopolis, ZipRecruiter)
- Industry directories (Procore, construction associations)
```

### Phase 2: Personnel Identification
```
Search Queries to Use:
- "site:linkedin.com [Company] [City] project manager"
- "site:linkedin.com [Company] [City] construction manager"
- "[Role] [Company] [City] LinkedIn profile"
- "\"Gold Seal\" [City] construction manager LinkedIn"

Key Roles to Target:
- Pre-Construction Manager
- Project Manager / Senior Project Manager
- Construction Manager
- Site Superintendent
- Field Operations Manager
- QA/QC Manager
- Project Director
```

### Phase 3: Data Structuring
```
CSV Fields:
- Name
- Current Role
- Company
- Location
- LinkedIn Profile URL
- Experience Level (Junior/Mid-Level/Senior)
- Notes (certifications, education, tenure)

Certifications to Flag:
- Gold Seal (GSC, P.GSC)
- P.Eng (Professional Engineer)
- PMP (Project Management Professional)
- CET (Certified Engineering Technologist)
- LEED AP
```

---

## Company Profile Template

```markdown
### [Company Name]
- **Headquarters:** [Address, City, Province]
- **Phone:** [Number]
- **Email:** [Email]
- **Website:** [URL]
- **Employees:** [Count if available]
- **Specialty:** [Services offered]
- **Current Openings:** [List roles]
- **Known Staff:** [Table of names/roles]
```

---

## Candidate Profile Template

```markdown
| Name | Role | Company | Location | LinkedIn | Level | Notes |
|------|------|---------|----------|----------|-------|-------|
| [Name] | [Title] | [Company] | [City] | [URL] | [Level] | [Certs/Education] |
```

---

## Key Edmonton Construction Companies (Reference)

| Company | Type | Notes |
|---------|------|-------|
| PCL Construction | General Contractor | Employee-owned, major Canadian |
| Chandos Construction | General Contractor | Edmonton-based, transparent salaries |
| Bird Construction | General Contractor | Acquired Stuart Olson 2025 |
| Graham Construction | General Contractor | Employee-owned |
| Kiewit | General Contractor | Civil/Infrastructure focus |
| EllisDon | General Contractor | National presence |
| Ledcor | General Contractor | Diversified industrial |
| Synergy Projects Ltd | General Contractor | Local Edmonton GC (~114 employees) |
| Stuart Olson | General Contractor | Now part of Bird Construction |

---

## Job Board Reference

| Platform | URL | Notes |
|----------|-----|-------|
| Job Bank Canada | jobbank.gc.ca | Government site, NOC codes |
| Glassdoor | glassdoor.ca | Salary data, company reviews |
| LinkedIn Jobs | linkedin.com/jobs | Professional profiles |
| Indeed | ca.indeed.com | High volume listings |
| Workopolis | workopolis.com | Canadian job board |
| ZipRecruiter | ziprecruiter.com | Aggregated listings |

---

## Search Tips

1. **LinkedIn Limitations:** Full employee directories require login; use search engines for public profiles
2. **Site-Specific Search:** Use `site:linkedin.com` to find public profiles without login
3. **Job Posting Dates:** Filter for postings within last 30-90 days for active hiring
4. **Salary Discovery:** Chandos and some employers post transparent ranges
5. **Certification Verification:** Gold Seal directory at goldsealcertification.com

---

## Output Files Structure

```
[project-folder]/
├── conversation-summary.md    # Full research summary
├── candidates-[region].csv    # Structured candidate database
└── companies-[region].csv     # Company directory (optional)
```

---

## Update Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | March 15, 2026 | Initial creation based on Synergy Projects / Edmonton research |

---

## Notes for Future Updates

- Add new companies discovered during research
- Expand candidate database with new profiles
- Update job market statistics quarterly
- Track salary range changes
- Note mergers/acquisitions (e.g., Bird-Stuart Olson)
- Add new job boards or sources as discovered
