---
name: health-vietnam
description: Query evidence-based medical guides, ICD-10/WHO ATC medical hubs, 41 WHO Asia-Pacific clinical calculators, Vietnam 2026 salary/PIT/BHXH calculators, and healthcare jobs via the zero-auth Health Vietnam Remote MCP server.
allowed-tools: ["WebFetch"]
author: Health Vietnam
homepage: https://healthvietnam.com/mcp
repository: https://github.com/healthvietnam/healthvietnam.com
tags:
  - health
  - medical
  - nutrition
  - clinical-calculators
  - mcp
  - healthcare
  - vietnam
  - southeast-asia
categories:
  - integrations
  - research
compatibility: Claude Code, Cursor, Antigravity, Codex, Windsurf, VS Code Copilot, and OpenClaw via Remote MCP (Streamable HTTP) or npx skills add.
keywords: [health, medical, clinical-calculators, nutrition, mcp, icd10, who-apac, vietnam, healthcare-jobs]
version: 1.0.0
license: Apache-2.0
---

# Health Vietnam MCP Integration Skill

Connect Claude Code and compatible AI agents to the **Health Vietnam** knowledge platform using its zero-auth, read-only **Remote MCP server** (`https://healthvietnam.com/mcp`, Streamable HTTP JSON-RPC) and open `SKILL.md` clinical workflows.

> **Educational Support Only:** Always preserve medical safety guardrails. Never diagnose, prescribe, or replace in-person emergency care, and always cite the canonical `https://healthvietnam.com/...` URLs returned by tool responses.

## What This Skill Provides

Health Vietnam exposes 9 read-only MCP tools without requiring API keys or sign-up:

1. **Multilingual Medical Search & Knowledge Graph (`vi`, `en`, `zh`, `lo`, `km`, `my`, `th`, `id`):**
   - `search_medical_guides`: Hybrid FTS5 + medical synonym + semantic search across evidence-based guides.
   - `search_medical_hubs`: Lookup standardized ICD-10 condition hubs, WHO ATC drug hubs, and vaccine hubs.
   - `get_medical_knowledge_graph`: 2-level medical knowledge graph around articles, topics, hubs (`disease:<slug>`, `drug:<slug>`, `vaccine:<slug>`), or clinical calculators.
   - `list_health_topics`: Browse primary medical specialties and canonical URLs by language.
2. **41 WHO Asia-Pacific Clinical & Nutrition Calculators:**
   - `recommend_clinical_tools`: Match symptoms or lab analyte keys (`creatinine`, `ast`, `alt`, `platelets`, `hba1c`, etc.) to relevant calculators and schemas.
   - `calculate_health_metric`: Deterministic clinical calculations (including WHO WPRO Asia-Pacific BMI thresholds `≥ 23.0` overweight / `≥ 25.0` obese, CKD-EPI 2021 eGFR, FIB-4, HOMA-IR/TyG, BMR/TDEE/WHtR, pregnancy due date & VNHA/ESC blood pressure).
   - `get_clinical_methodology`: Full clinical methodology dossier, formulas, SI vs. `mg/dL` unit notes, limitations, and citations.
3. **Vietnam Healthcare Career & Compensation Tools:**
   - `search_healthcare_jobs`: Search live clinical, nursing, pharmacy, and HealthTech openings across verified hospitals and clinics in Vietnam.
   - `calculate_vn_salary_benefits`: Stateless Vietnam 2026 gross-net salary, 5-bracket PIT, medical tax deduction, healthcare staff allowances, maternity, sick leave, and BHXH benefits calculator.

## Remote MCP Configuration

Add the zero-auth Remote MCP server to your Claude Code MCP settings:

```json
{
  "mcpServers": {
    "health-vietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

Or install all 5 specialized domain skills directly from the upstream open pack:

```bash
npx skills add healthvietnam/healthvietnam.com
```

## Workflow & Safety Guidelines

1. Use `list_health_topics` or `search_medical_guides` for evidence-based medical questions, passing the matching ISO language code (`en`, `vi`, `zh`, `th`, `id`, `lo`, `km`, `my`).
2. For lab values or anthropometric/nutrition metrics, call `recommend_clinical_tools` first (or `get_clinical_methodology` for input schemas), verify units (`mmol/L` / `µmol/L` vs. `mg/dL`), and run `calculate_health_metric`.
3. If urgent red-flag symptoms appear (for example chest pain, stroke signs, severe dyspnea, or blood pressure `≥ 180/120 mmHg`), advise immediate emergency medical attention before informational context.
4. Cite exact canonical URLs returned by the MCP responses so users can review sources and interactive calculators directly.

## Examples

### Example 1: Lab Result & Clinical Ratio Check
**User Request:** "Calculate CKD-EPI 2021 eGFR and explain the methodology for a 45-year-old male with serum creatinine 1.1 mg/dL."

**Expected Behavior:**
1. Call `get_clinical_methodology` with `tool: "egfr"` and `lang: "en"` to inspect schema and clinical caveats.
2. Call `calculate_health_metric` to compute the result deterministically.
3. Present the educational interpretation alongside the canonical `https://healthvietnam.com` calculator link and reminder to review labs with a licensed clinician.

### Example 2: WHO Asia-Pacific Nutrition Assessment
**User Request:** "Compare BMI and WHtR targets using Asia-Pacific cutoffs for height 170 cm, weight 71 kg, waist 88 cm."

**Expected Behavior:**
1. Call `recommend_clinical_tools` / `calculate_health_metric` for BMI and WHtR.
2. Report results using WHO Asia-Pacific BMI cutoffs (`23.0` overweight, `25.0` obesity) with canonical citation links.
