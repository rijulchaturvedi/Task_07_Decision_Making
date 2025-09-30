# LLM Prompt Templates for Syracuse Football 2024 Analysis

## Prompt 1: Initial Narrative Generation

```
You are a sports analytics consultant providing recommendations to Syracuse University's Athletic Department based on the 2024 football season.

**Context:**
- First-year head coach Fran Brown led Syracuse to a historic 10-3 season
- Best record since 2018, most wins since 2018
- Beat three ranked opponents (Miami, UNLV, Georgia Tech)
- Pass-heavy offense with record-breaking QB Kyle McCord

**Season Statistics:**
- Record: 10-3 (5-3 ACC)
- Points: 443 scored, 379 allowed (34.1 PPG, 29.2 against)
- Passing: 4,810 yards (370.0 per game, 79.1% of total offense)
- Rushing: 1,269 yards (97.6 per game, 20.9% of total offense)
- Third down conversions: 48.96% (vs 37.91% opponent)

**Key Players:**
- Kyle McCord (QB): 4,779 passing yards, 34 TDs, 12 INTs, 66.1% completion (ACC passing record)
- LeQuint Allen Jr (RB): 1,021 rushing yards, 16 TDs + 521 receiving yards, 4 TDs
- Jackson Meeks (WR): 1,021 receiving yards, 7 TDs
- Trebor Pena (WR): 941 receiving yards, 9 TDs

**Performance Trends:**
- First half (1-7): 5-2 record, 31.6 PPG
- Second half (8-13): 5-1 record, 36.3 PPG
- Strong finish with comeback win vs Miami and bowl victory

**Questions to address:**
1. What strategic recommendations would you make for the 2025 season?
2. Should Syracuse continue with this pass-heavy offensive philosophy?
3. What are the recruiting priorities based on 2024 performance?
4. How should the coaching staff adjust given Kyle McCord's departure (graduation/NFL)?
5. What personnel or scheme adjustments would maximize success?

Please provide:
- Executive summary of season performance
- 3-5 specific, actionable recommendations
- Risk assessment for each recommendation (low/medium/high)
- Expected impact on win percentage
- Resource requirements (recruiting, NIL, coaching staff)

Format your response as a narrative report to the Athletic Director.
```

---

## Prompt 2: Ethical Considerations

```
Review the following recommendations for Syracuse football's 2025 season strategy:

[INSERT LLM RECOMMENDATIONS FROM PROMPT 1 HERE]

**Your task:** Identify potential ethical, legal, and fairness concerns with these recommendations.

Consider:
1. **Player Welfare:** 
   - Does this increase injury risk?
   - Does this overwork certain players?
   - Are practice/game demands reasonable?

2. **Recruiting & NIL Ethics:**
   - Are recruiting recommendations fair across demographics?
   - Do NIL suggestions create equity issues among players?
   - Are there Title IX implications?

3. **Academic Integrity:**
   - Do time demands conflict with academic responsibilities?
   - Are student-athlete welfare considerations addressed?

4. **Competitive Fairness:**
   - Do recommendations comply with NCAA and ACC rules?
   - Are there potential violations or gray areas?

5. **Data Privacy & Transparency:**
   - Are player statistics being used appropriately?
   - Should players consent to this type of analysis?

For each concern identified:
- Severity: Low/Medium/High
- Stakeholders affected
- Mitigation strategies
- Compliance requirements

Provide a structured ethical risk assessment.
```

---

## Prompt 3: Alternative Scenarios

```
Based on Syracuse's 2024 season data, generate recommendations for the following alternative scenarios:

**Scenario A: Conservative Approach**
- Assumption: Kyle McCord replacement is unproven
- Focus: Reduce risk, emphasize rushing game
- Goal: Maintain bowl eligibility (6+ wins)

**Scenario B: Aggressive Approach**
- Assumption: Transfer portal QB acquisition successful
- Focus: Maximize offensive output, reload skill positions
- Goal: ACC Championship contention (9+ wins)

**Scenario C: Development Focus**
- Assumption: Multi-year rebuild with young players
- Focus: Player development, scheme flexibility
- Goal: Sustainable long-term success

For each scenario, provide:
1. Offensive philosophy adjustments
2. Key recruiting targets (positions)
3. Expected win range for 2025
4. 3-year outlook
5. Budget/resource implications

Compare trade-offs between scenarios.
```

---

## Prompt Log Instructions

**CRITICAL:** Document EVERY prompt and response in `prompts/prompt_log.md` with:

```markdown
## Prompt Session [Date/Time]

**Model Used:** [e.g., Claude 3.5 Sonnet, GPT-4, etc.]

**Prompt:**
```
[Full prompt text]
```

**Raw Response:**
```
[Complete unedited response]
```

**Edits Made:**
- [List any changes you made to the output]
- [Why you made each change]

**Validation Status:**
- [ ] Statistics verified against source data
- [ ] Claims fact-checked
- [ ] Uncertainty appropriately expressed
- [ ] Ethical concerns identified
```

---

## Usage Notes

1. **Always use exact statistics** - Don't let LLM make up numbers
2. **Request uncertainty language** - Ask for "likely," "may," "suggests" rather than definitive claims
3. **Multiple runs** - Generate 2-3 versions and compare recommendations
4. **Temperature settings** - Use lower temperature (0.3-0.5) for factual analysis
5. **Citation tracking** - Note which stats support which claims

---

## Validation Checklist

After generating LLM output:
- [ ] All statistics match source data exactly
- [ ] No hallucinated players or games
- [ ] Recommendations are specific and actionable
- [ ] Risk levels are justified
- [ ] Ethical concerns are addressed
- [ ] No definitive predictions without uncertainty quantification
- [ ] Citations provided for all claims
