## Project Description

The goal of this project was to simulate the types of analysis performed daily from health informaticians, medical billing specialists, and healthcare data analysts. Being able to understand claims data is essential for many different things like coding accuracy audits and clinical quality reportings. It also helps you develop skills like analyzing provider billings patterns and performing multi-table joins aggregations. In this case I am a data analyst for Stony Brook University Hospital where I am analyzing billing patterns identifying the most common diagnoses and procedures, and understanding payer mix to support operational decision-making.

## Data Source Information
The claims consists of three csv files. The first being the Header file which contains one row per claim with high level information. The second being Line file which contains one row per service line. The third being Code file which contains diagnosis codes (ICD-10). 

## How to Run Notebook

When I was first making the google colab the first thing you wanted to do was add the three csv files to the colab so you can run the code. Then when you look at my colab you will be able to see how the code was run and what way it should be worded.

## Key Findings

*   **Provider Dominance:** 'SB INTERNISTS' is the leading billing provider with 152 claims, significantly higher than the next provider, 'SB SURGICAL ASSOCIATES', which has 81 claims.
*   **Payer Concentration:** 'MEDICARE' overwhelmingly dominates the payer landscape, accounting for 62.37% of all claims, indicating a patient demographic heavily reliant on government-sponsored health insurance. The next largest payer, 'HEALTHFIRST FFS', only accounts for 11.86% of claims.
*   **Prevalent Diagnoses:** The most common diagnosis codes point to a high incidence of respiratory and cardiovascular issues, with 'J96.01' (Acute respiratory failure) appearing 62 times, and 'I10' (Essential hypertension) and 'E78.5' (Hyperlipidemia) both appearing 49 times.
*   **Frequent Critical Care:** Procedure code '99291' (CRITICAL CARE, INITIAL FIRST HOUR) is the most frequently billed procedure with 68 occurrences, suggesting a significant volume of high-acuity patient care.
*   **Key Service Locations:** The majority of claims originate from 'INPATIENT' settings (59.54%), followed by 'DOCTOR'S OFFICE' (34.02%), highlighting these as the primary sites of care delivery within the dataset.
*   **Claims with High Service Line Counts**: Several claims were identified with 5 or more service lines. For example, claim `36668119` had 6 service lines and total charges of \$1030, while claim `36794825` had 7 service lines and total charges of \$1163.
*   **Diagnosis-Procedure Combinations**: When analyzing claims associated with the procedure code '99291', the most frequently occurring diagnosis code was identified as 'J96.01', appearing 53 times.
*   **Charges by Payer**: 'MEDICARE' emerged as the payer with the highest total charges, amounting to \$131,008 across 242 claims. This was significantly higher than the next top payer, 'HEALTHFIRST FFS', which had total charges of \$29,794 from 46 claims.
*   The average charges per claim type and primary payer vary significantly, as observed in the visualization.
*   Certain payer-claim type combinations show notably higher average charges; for example, `BLUES EXCHANGE` and `CIGNA HMO` generally exhibit higher average charges compared to `MEDICARE`.
*   `MEDICARE` tends to have lower average charges per claim, which could be attributed to governmental pricing regulations or the typical services covered for its beneficiaries.
*   For some payers, average charges appear consistent across different claim types, suggesting a uniform pricing structure or similar service types billed under those claims.
*   The `payer_claimtype_charges` DataFrame showed specific examples, such as `AETNA` with `ClaimType P` having an average charge of \$1155.00, and `DIRECT SELF PAY` with `ClaimType P` having an average charge of \$1095.83.

## Required Libraries

pip install -r requirements.txt