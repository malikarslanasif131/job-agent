# Job agent run

```text
PS D:\job-agent> uv run agent.py
Q: Find one job that fits my profile and draft an application for it.

step 1: model calls read_profile({})
         result: # My profile

This repo is public, so do not put your phone number, email or home address here.

- Name: Malik Arslan Asif
- City: Rawalpindi, Pakistan (looking for remote work)
- Looking for: Full st
step 2: model calls search_jobs({"keyword": "full stack"})
         result: Jobs open to Pakistan, from himalayas.app:
- Full-Stack AI Engineer at Pavago | level: Mid-level | https://himalayas.app/companies/pavago/jobs/full-stack-ai-engineer
  Full-Stack AI Engineer Position
step 3: model calls search_jobs({"keyword": "Node.js"})
         result: Jobs open to Pakistan, from himalayas.app:
- Senior Software Engineer (Node.js/Python) at Opinov8 | level: Senior | https://himalayas.app/companies/opinov8/jobs/senior-software-engineer-node-js-python
step 4: model calls save_application({"company": "Human Power BG", "job_title": "Full-Stack Node.js & React Developer", "url": "https://himalayas.app/compani)
         result: Saved applications/human-power-bg-full-stack-node-js-react-developer.md and updated the tracker.

A: **Job chosen:**
**Full‑Stack Node.js & React Developer** at **Human Power BG**
🔗 **Link:** https://himalayas.app/companies/human-power-bg/jobs/full-stack-node-js-react-developer

**Why it fits:**
- Your profile lists **4+ years of full‑stack experience** with **Node.js** and **React.js** (plus React Native).
- The role is mid‑level, matching your experience level.
- Your projects (Mandala Studio, 100‑year Ramadan Calendar app, PiP Notes) demonstrate hands‑on use of the same technologies.

**What’s missing:**
- The listing doesn’t specify a required years‑of‑exact‑match, but your 4 years of commercial full‑stack work meet the mid‑level expectation. No major gaps.

**Source:** All job data are from **himalayas.app** (jobs open to Pakistan).
PS D:\job-agent>
```
