# Task 07 Quick Start Guide
## Get Started in 30 Minutes

This guide walks you through setting up and running your Task 7 analysis step-by-step.

---

## 📦 What You've Received

I've created 6 essential files for you:

1. **syracuse_analysis.py** - Main Python script (runs the analysis)
2. **llm_prompt_template.md** - Ready-to-use prompts for LLMs
3. **STAKEHOLDER_REPORT_TEMPLATE.md** - Structure for your final report
4. **README.md** - Repository documentation
5. **PROCESS_LOG.md** - Template to track your work
6. **QUICK_START_GUIDE.md** - This file!

---

## 🚀 Setup (10 minutes)

### Step 1: Create Your Repository

```bash
# On GitHub: Create new repository named "Task_07_Decision_Making"
# Make it public

# On your computer:
git clone https://github.com/YOUR_USERNAME/Task_07_Decision_Making.git
cd Task_07_Decision_Making
```

### Step 2: Create Directory Structure

```bash
mkdir -p data/raw data/processed
mkdir -p analysis/notebooks analysis/scripts
mkdir -p prompts outputs/llm_outputs outputs/visualizations
mkdir -p reports process_documentation
```

### Step 3: Copy Files Into Your Repo

Place the files I created in these locations:

```
Task_07_Decision_Making/
├── README.md                              (from artifact #4)
├── QUICK_START_GUIDE.md                   (this file)
├── analysis/
│   └── syracuse_analysis.py               (from artifact #1)
├── prompts/
│   └── llm_prompt_template.md             (from artifact #2)
├── reports/
│   └── STAKEHOLDER_REPORT_TEMPLATE.md     (from artifact #3)
└── process_documentation/
    └── PROCESS_LOG.md                     (from artifact #5)
```

### Step 4: Install Python Dependencies

```bash
# Create requirements.txt
cat > requirements.txt << EOF
pandas==2.0.3
numpy==1.24.3
scipy==1.11.1
matplotlib==3.7.2
seaborn==0.12.2
scikit-learn==1.3.0
EOF

# Install
pip install -r requirements.txt
```

### Step 5: Add Your Data

Save the Syracuse 2024 statistics PDF to:
```
data/raw/syracuse_2024_stats.pdf
```

---

## ⚡ Run Your First Analysis (5 minutes)

### Test the Analysis Script

```bash
cd analysis
python syracuse_analysis.py
```

**Expected output:**
- Console will print statistics with confidence intervals
- A PNG file will be created: `syracuse_2024_analysis.png`
- Takes ~30 seconds to run

**If you see this, you're ready! ✅**

---

## 🤖 Generate LLM Narrative (10 minutes)

### Step 1: Choose Your LLM

Options:
- **Claude** (https://claude.ai) - Free, excellent for factual analysis
- **ChatGPT** (https://chat.openai.com) - Free version available
- **Gemini** (https://gemini.google.com) - Free

### Step 2: Use the Prompt Template

Open `prompts/llm_prompt_template.md` and copy **Prompt 1: Initial Narrative Generation**

Paste into your chosen LLM.

### Step 3: Save the Output

1. Copy the LLM's complete response
2. Save as: `outputs/llm_outputs/narrative_v1_raw.txt`
3. Don't edit it yet! Save the raw output first.

### Step 4: Document the Prompt

In `prompts/prompt_log.md`, document:
- Date/time
- Model used (e.g., "Claude 3.5 Sonnet")
- Full prompt text
- Full response text

---

## ✅ Validate LLM Output (20 minutes)

### Critical Task: Fact-Check Every Claim

Open your `narrative_v1_raw.txt` and go through line by line:

**For each statistical claim:**
1. Does it match the PDF? ✅ or ❌
2. If external (like "ACC record"), can you verify? ✅ or ❌
3. If unverifiable, remove it ❌

**Create validation checklist:**
```markdown
## Validation Checklist - [Date]

| Claim | Location | Source | Status |
|-------|----------|--------|--------|
| "4,779 passing yards" | Line 12 | PDF p.2 | ✅ Verified |
| "ACC record" | Line 15 | External research | ✅ Confirmed |
| "Top 5 nationally" | Line 23 | Not in data | ❌ Removed |
```

### Make Your Edits

1. Copy `narrative_v1_raw.txt` to `narrative_v1_edited.txt`
2. Make corrections
3. Document every change in `prompts/prompt_log.md`:

```markdown
**Edits Made:**
1. Line 23: Removed "ranked top 5 nationally"
   - Reason: Not in source data, cannot verify
2. Line 45: Changed "will improve" to "may improve"
   - Reason: Add uncertainty language
```

---

## 📊 Fill In Your Report (45 minutes)

### Use the Template

Open `reports/STAKEHOLDER_REPORT_TEMPLATE.md`

### Fill In These Sections First:

**1. Executive Summary (15 min)**
- Use validated LLM output
- Add your confidence intervals from Python analysis
- List 3-5 recommendations

**2. Findings (15 min)**
- Copy statistics from Python output
- Include the generated visualization
- Reference confidence intervals

**3. Recommendations (15 min)**
- Take LLM suggestions
- Add your statistical validation
- Organize into Low/Medium/High risk tiers

### Mark LLM Content

Any text from the LLM should be marked:
```markdown
[LLM] This analysis suggests that Syracuse's pass-heavy approach...
```

---

## 📝 Document Your Process (30 minutes)

### Fill Out PROCESS_LOG.md

Go day-by-day and document:
- What you did
- How long it took
- Decisions you made
- Challenges you faced

**Example entry:**
```markdown
## Day 1: Setup
**Date:** Oct 1, 2024
**Time:** 2 hours

**Activities:**
1. Created repository
2. Downloaded data
3. Set up Python environment

**Decisions:**
- Used bootstrap CIs instead of parametric
- Reasoning: Small sample size (n=13)

**Challenges:**
- PDF data extraction was manual
- Took longer than expected (1.5 hours)
```

---

## ✨ Final Checklist

Before submitting, verify:

- [ ] All code runs without errors
- [ ] Statistics match source PDF
- [ ] LLM output validated and documented
- [ ] Visualizations generated
- [ ] Stakeholder report complete
- [ ] Process documentation filled out
- [ ] README updated with your info
- [ ] Repository pushed to GitHub
- [ ] Email sent to jrstrome@syr.edu

---

## 📧 Submission Template

```
To: jrstrome@syr.edu
Subject: Task 07 Submission - [Your Name]

Dear Professor Stromer-Galley,

I have completed Task 07: Ethical Decision Making.

Repository: https://github.com/YOUR_USERNAME/Task_07_Decision_Making

Key deliverables:
- Stakeholder report with statistical validation
- Bootstrap confidence intervals (95%)
- Complete LLM prompt/response log
- Ethical analysis and recommendations
- Process documentation

Qualtrics survey completed: [Date]
Total time: [X] hours

Thank you,
[Your Name]
```

---

## 💡 Pro Tips

### Time Management
- **Day 1-2:** Setup + Data Analysis (6 hours)
- **Day 3-4:** LLM + Validation (6 hours)
- **Day 5-6:** Report Writing (8 hours)
- **Day 7:** Review + Submit (3 hours)
- **Total:** ~23 hours (plan for 25-30 with buffer)

### Common Mistakes to Avoid
1. ❌ Don't skip LLM validation (instructor checks this!)
2. ❌ Don't use statistics without confidence intervals
3. ❌ Don't forget to document your process
4. ❌ Don't wait until last minute for submission

### What Matters Most
According to the assignment, the instructor cares about:
1. **Process documentation** ⭐⭐⭐ (most important)
2. Statistical rigor (CIs, validation)
3. Ethical considerations
4. LLM transparency
5. Reproducibility

---

## 🆘 Troubleshooting

### Python Script Won't Run
```bash
# Check Python version
python --version  # Need 3.8+

# Reinstall packages
pip install --upgrade -r requirements.txt
```

### LLM Gives Weird Output
- Try lower temperature (0.3-0.4)
- Be more specific in prompt
- Provide exact statistics in prompt

### Can't Verify LLM Claims
- If you can't verify it, remove it
- Better to have less content than unverified content
- Document why you removed it

### Running Out of Time
**Priority order if time-crunched:**
1. ✅ Statistical validation (must have)
2. ✅ Process documentation (must have)
3. ✅ LLM validation (must have)
4. ⚠️ Polished report (important but can be concise)
5. ⚠️ Extra visualizations (nice to have)

---

## 🎯 Success Criteria

You'll know you're done when:
- ✅ Someone else could reproduce your analysis
- ✅ Every stat has a confidence interval
- ✅ You can explain every decision you made
- ✅ All LLM claims are verified
- ✅ Ethical concerns are addressed
- ✅ Repository is organized and documented

---

## 📚 Reference

**Key Files by Purpose:**

| Need to... | Use this file |
|------------|---------------|
| Run analysis | `analysis/syracuse_analysis.py` |
| Generate LLM text | `prompts/llm_prompt_template.md` |
| Write final report | `reports/STAKEHOLDER_REPORT_TEMPLATE.md` |
| Track your work | `process_documentation/PROCESS_LOG.md` |
| Explain your repo | `README.md` |

---

## ✉️ Questions?

If you get stuck:
1. Check the assignment document
2. Review the template comments
3. Email instructor: jrstrome@syr.edu

---

**Good luck! You've got everything you need to succeed! 🎉**
