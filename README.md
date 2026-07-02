# Azure Policy Compliance Remediation

## Project Summary
This repository documents Azure Policy compliance remediation work performed for cloud resources.  
The objective was to identify non-compliant Azure resources using KQL queries, analyze the policy violations, remediate them manually, and validate compliance status after remediation.

## Scope
- Azure Policy compliance review
- KQL-based non-compliant resource identification
- Manual remediation of policy violations
- NSG rule validation and testing
- Evidence collection
- SOP creation for future remediation

## Key Activities
- Queried Azure Resource Graph to identify non-compliant policies
- Reviewed policy assignment and compliance reason
- Performed manual remediation on affected Azure resources
- Tested NSG rules after remediation
- Captured evidence before and after remediation
- Prepared reusable SOP and checklist

**## Repository Structure**
```text
SOP/
  compliance-remediation-sop.md
  nsg-testing-sop.md

KQL/
  non-compliant-policies.kql

Evidence/
  before-remediation/
  after-remediation/

**## Future Scope**
- Automate compliance checks using scripts
- Automate evidence collection
- Add Terraform-based remediation examples
- Create reusable remediation runbooks


Interview-Prep/
  interview-questions.md
  star-format-answer.md
