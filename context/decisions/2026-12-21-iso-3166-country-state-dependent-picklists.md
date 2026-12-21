# ADR-009 — ISO 3166 dependent Country/State picklists on Program State Authorization

- **Status:** Accepted
- **Date:** 2026-12-21
- **Deciders:** Cameron Henrie

## Decision
- Country__c and State__c on NEP_Program_State_Authorization__c use two new global value sets: ISO_Country (all 249 ISO 3166-1 countries, value = alpha-2 code, label = ISO name, default US) and ISO_State_Province (ISO 3166-2, value = 2-letter code, label = name).
- State scope: **US + Canada, 70 values** (57 US incl. DC and outlying areas AS, GU, MP, PR, UM, VI; 13 Canadian provinces/territories).
- State__c is dependent on Country__c.
- Fields are **deleted and recreated with the same API names** (0 records), because Salesforce refuses to switch a picklist's global value set in place ("Cannot change which global value set this picklist uses", seen in a check-only deploy).
- The org's shared Country/State global value sets are left unchanged (54+ other fields use them).
- StateMustBeUSJurisdiction switches to codes: Country = US and State in the 53 project jurisdictions.

## Verified state (2026-12-21)
- ISO_Country (249) and ISO_State_Province (70) deployed to ncuedu--dev1, deploy 0AfWG00000Kcy660AB; counts read back by retrieve.
- Deleting State__c is blocked: check-only deploy returned "This custom field is referenced elsewhere in salesforce.com. : Flow Version - 301WG00001Xcf6x." (the leftover inactive flow RT_Program_State_Authorization_Set_System_Fields). An admin must delete that flow in Setup → Flows first.
