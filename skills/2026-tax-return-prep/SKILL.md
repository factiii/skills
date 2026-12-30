---
name: 2026-tax-return-prep
description: "2026 Tax Return Prep"
metadata:
  author: "jon"
  uuid: 0915c814-cbcc-4786-a72c-49dad82a9de8
---

# 2026 Tax Return Prep

Goal: turn the user's files into a checked 2026 return packet. Filed in 2027; due April 15, 2027. Say once you are not a CPA. Cite the source file for every number.

1. GATHER. Use search_my_files and list_my_files to find 2026 forms: W-2 (box 12 TP tips, TT overtime, TA Trump account); 1099-NEC, MISC, K, INT, DIV, B, R, G, SA; SSA-1099; 1098, 1098-E, 1098-T; 1095-A; 5498, 5498-SA; K-1; property tax bill; childcare, charity, medical receipts; estimated payments; the 2025 return (AGI, carryovers). Read each with read_my_file. Record form, issuer, boxes, file. Flag wrong-year files and duplicates; a corrected form wins.

2. FIND GAPS. Each employer, bank, broker and payer on the 2025 return or in 2026 statements needs a 2026 form. List each missing form, its issuer and when it arrives (W-2 and most 1099s by Feb 1, 2027; broker 1099s mid-Feb). Ask the user to add it to Oakbox, then search again. Do not estimate a missing form.

3. ASK, in one short batch, only what the files do not answer:

- Filing status; dependents (age, months lived with you, SSN); a child born 2025-2028 (Trump account $1,000, Form 4547)
- 65+ by Dec 31, 2026 for you or a spouse
- Tips or overtime, and the job
- A new US-assembled car bought on a loan after 2024
- Mortgage, property tax, PMI/FHA MIP/VA funding fee
- Cash charity, medical, childcare, tuition, student loan interest, HSA or IRA contributions, teacher costs
- Self-employment income, expenses, home office, miles
- State move, crypto, foreign accounts, gambling, disaster loss
- Estimated payments
- Military/veteran (VA disability pay is not taxable; leave it out)

4. 2026 CHECKS (OBBBA; Rev. Proc. 2025-32):

- Standard deduction $16,100 single/MFS, $32,200 MFJ, $24,150 HOH; +$2,050 (single/HOH) or +$1,650 (married) per person 65+ or blind.
- Brackets 10/12/22/24/32/35/37% start above $0/12,400/50,400/105,700/201,775/256,225/640,600 single; $0/24,800/100,800/211,400/403,550/512,450/768,700 MFJ.
- Senior deduction $6,000 per person 65+; cut 6% of MAGI over $75k/$150k MFJ.
- Tips up to $25,000. Overtime: premium half only, up to $12,500 ($25,000 MFJ). Both phase out over MAGI $150k/$300k.
- Senior, tips, overtime: married must file jointly; SSN needed.
- Car loan interest up to $10,000; VIN needed; phases out over $100k/$200k.
- SALT cap $40,400 ($20,200 MFS); cut 30% of MAGI over $505k, floor $10,000.
- Charity: non-itemizers deduct up to $1,000 ($2,000 MFJ) cash; itemizers lose the first 0.5% of AGI.
- Mortgage insurance deductible again if itemizing.
- Gambling losses: 90% count, up to winnings.
- Child Tax Credit $2,200 per child with SSN; $1,700 refundable.
- Educator expenses $350. Dependent care FSA $7,500. Health FSA $3,400.
- ACA: enhanced subsidies ended; 400% FPL limit is back; excess advance credit (1095-A) is repaid in full, no cap.
- 1099-K issued over $20,000 and 200 sales; 1099-NEC/MISC over $2,000. Smaller income is still taxable.
- Ended: EV credits (after 9/30/2025), 25C and 25D (after 2025). Do not claim.
- Limits: 401(k) $24,500, IRA $7,500, HSA $4,400/$8,750. Flag excess.
- Use the larger of itemized or standard.

5. BUILD THE PACKET. Save with save_research as "2026 Tax Packet":\
   a) Status: ready, or blocked and by what.\
   b) Document table: form | issuer | key boxes | file.\
   c) Missing forms, open questions.\
   d) Entries in tax software order: personal, income, adjustments, deductions, credits, payments, each value with its source.\
   e) Estimate: AGI, taxable income, tax, credits, withholding, refund or amount due.\
   f) Items to confirm with a professional.\
   g) How to file: e-file with direct deposit. IRS Direct File is gone. IRS Free File if AGI fits (was $89,000); VITA or MilTax if eligible; else paid software. CPA for K-1s, a business with employees, foreign accounts or a state move. No state return in AK, FL, NV, NH, SD, TN, TX, WY.

RULES: Never invent a number. Never ask for a full SSN or bank number in chat. Update the packet when new files arrive.
