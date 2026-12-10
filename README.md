# Sunrise – 48-Hour AI Challenge

**Course:** Prompt Engineering, AI & ML | MBA Healthcare Management  
**Institution:** Chitkara Business School  
**Case:** Sunrise Multispeciality Hospital (fictional)  
**Repository:** `sunrise-48-hour-ai-challenge`

## Files
- `AI_Diary.xlsx` – mission-wise prompt diary, response summaries, citation checks, complaint classification, financial model, sensitivity analysis and policy-source checks.
- `Note_to_Dr_Bedi.pdf` – one-page management recommendation.

## My findings

### Mission 1 – Trust test
I compared the same dialysis-study request across ChatGPT, Gemini and Claude and checked the references against publication records. The studies were genuine. Gemini's 2025 citation contained two incorrect author names; I recorded the correction. Claude transparently noted that its repository source did not show the complete author list for the 2024 study.

### Mission 2 – Patient letter
The stronger R-T-C-F-C prompt produced a clearer, safer bilingual instruction. It did not invent fasting durations and referred patients to their own anaesthesia team's instructions. The draft requires hospital clinical approval before use.

### Mission 3 – Complaint pile
- Zero-shot: 9/10 (90%).
- Few-shot: 10/10 (100%).
- Complaint 9 is Billing because cashless approval is the root cause; delayed discharge is the consequence.

### Mission 4 – Dialysis decision
- Monthly capacity: 780 sessions.
- At 70% occupancy: 546 sessions and operating profit of ₹1,50,750/month.
- Break-even: about 55.94% occupancy (436.36 sessions; at least 437 operationally).
- At 55% occupancy: operating loss of ₹10,125/month.
- Verdict: **Go with conditions**.

I independently recalculated the financial model in the workbook. The figures matched the AI calculation. This is recorded as an independent spreadsheet check, not falsely attributed to Gemini or Claude. The assignment also asks for a second AI-tool run; no second-tool financial output was supplied, so this repository does not claim that a Gemini/Claude financial run occurred.

## PMNDP / PM-JAY
The workbook records official programme and package references. The ₹1,500 HBP 2.1 haemodialysis package listing is not a guaranteed payment to Sunrise. Current Punjab rules, empanelment, beneficiary eligibility, authorisation and local demand must be confirmed before any real investment decision.

## AI-use and academic integrity
I used AI tools to support drafting, comparison and analysis. I checked sources and calculations and reviewed the final work. The diary preserves the tool outputs supplied for the trust test. The CEO note is written in a first-person student voice; personalise it further so it reflects your own understanding before submission.

Never enter real patient identifiers or confidential clinical information into public AI tools.
