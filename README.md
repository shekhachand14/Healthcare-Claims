# Healthcare-Claims
SQL Analysis in Healthcare Claims

# Claim Type Cost Breakdown #
Select
   claim_type,
   SUM(billed_amount) AS Total_billed_amount,
   SUM(paid_amount) AS Total_paid_amount,
   COUNT(*) AS Number_of_claims
 From claims
 Group by claim_type
 Order by Total_paid_amount Desc;

 # CPT & ICD cost Drivers #
 # Top 10 CPT codes by total paid
 Select
   cpt_code,
   SUM(paid_amount) AS Total_paid_amount,
   COUNT(*) AS claim_count,
   SUM(paid_amount) *1.0/ COUNT(*) AS average_paid_per_claim
From claims
Group by cpt_code
Order by Total_paid_amount Desc
Limit 10;

**#Top 10 ICD codes by total paid**
Select
  icd_code,
  SUM(paid_amount) AS Total_paid_amount,
  COUNT(*) AS claim_amount,
  SUM(paid_amount) *1.0/ COUNT(*) AS average_paid_per_claim
From claims
Group by icd_code
Order by Total_paid_amount
Limit 10;

# Member-Level Analysis#
# Total paid amount per member
Select 
  member_id,
  SUM(paid_amount) AS Total_paid_amount_per_member
From claims
Group by member_id
Order by Total_paid_amount_per_member Desc;

#Breakdown for top 5–10 members by claim_type#
With top_members AS (
Select member_id
From claims
Group by member_id
Order by SUM(paid_amount) Desc
Limit 10
)
Select 
  c.member_id,
  c.claim_type,
  SUM(c.paid_amount) AS Total_paid_amount
From claims c
JOIN top_members tm ON c.member_id = tm.member_id
Group by c.member_id, c.claim_type
Order by c.member_id, Total_paid_amount Desc;

# Billed vs Paid Ratio #
# claim_type#
Select 
  claim_type,
  AVG(CASE WHEN billed_amount > 0 THEN paid_amount *1.0/ billed_amount ELSE NULL END) AS avg_paid_ratio
From claims
group by claim_type
Order by avg_paid_ratio Desc;

# Provider#
Select
  provider_id,
  AVG(CASE WHEN billed_amount > 0 THEN paid_amount *1.0/ billed_amount ELSE NULL END) AS avg_paid_ratio
From claims
group by provider_id
Order by avg_paid_ratio Desc;

# CPT Code#
Select
  cpt_code,
  AVG(CASE WHEN billed_amount > 0 THEN paid_amount  *1.0/ billed_amount ELSE NULL END) AS avg_paid_ratio
From claims
group by cpt_code
Order by avg_paid_ratio Desc;
