# Skill Tag Audit Write-Up

## 1. Check Rules
- **Right:** Canonical skill from `skill-list.csv` (after alias normalization) explicitly required in the JD.
- **Wrong:** Off-list/unmentioned tag (including soft skills like Teamwork/Leadership) or optional/bonus skill tagged as a required tag.
- **Missed:** Required skill present in the JD body but absent from `model_tags`.

## 2. Results (50 JDs)
- Right: 152 | Wrong: 48 | Missed: 45
- Precision: 0.760 | Recall: 0.772

## 3. Three Failure Patterns
1. **Off-list / unmentioned tags** (22 off-list): e.g., JD001 (Teamwork), JD003 (Leadership), JD004 (SAP).
2. **Nice-to-have / bonus over-tagging** (14 cases): e.g., JD004 (SEO), JD005 (Social Media Marketing), JD009 (Zendesk).
3. **Missed required skills** (45 cases): e.g., JD001 (Data Cleaning), JD002 (React), JD003 (Git).

## 4. First Fix & Verification
- **Fix:** Normalize aliases to `skill-list.csv`, drop tags not in the allowlist, and exclude bonus/nice-to-have clauses from required extraction.
- **Check:** Re-run on all 50 JDs and confirm wrong tags and missed skills both decrease.
