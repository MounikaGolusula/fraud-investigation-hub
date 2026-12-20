Fraud Investigation Hub, Team BroCode, VBIT Hyderabad
SNU HackNow India 2026, Problem Statement 25
ServiceNow scoped app: x_snc_financial_0 (Australia release)
Backup taken: 18 Dec 2026

WHAT IS IN EACH FOLDER
1 App                  The app itself (tables, scripts, pages, flows, roles).
2 Data                 The records, one XML file per table.
3 Scripts              The AI script as plain text.
4 Test evidence files  The made-up evidence files used in the demo cases.
5 Video                The submitted video and the raw clips.
6 Deck and docs        The presentation and the video plan.

TO RESTORE ON A NEW SERVICENOW INSTANCE
1. Load "1 App/FraudHub app update set.xml":
   Retrieved Update Sets > Import Update Set from XML > Preview > Commit

2. Load the files in "2 Data" in this order
   (open the table's list > right-click a column heading > Import XML):

   Settings first:
     x_snc_financial_0_checklist_template_list
     x_snc_financial_0_deadline_rule_list
     x_snc_financial_0_guidance_rule_list
   Then the cases:
     x_snc_financial_0_fraud_case_list
     x_snc_financial_0_fraud_task_list
     x_snc_financial_0_evidence_list
     x_snc_financial_0_custody_event_list
     x_snc_financial_0_entity_list
     x_snc_financial_0_case_entity_link_list
     x_snc_financial_0_guidance_suggestion_list
     x_snc_financial_0_ai_audit_log_list
     x_snc_financial_0_ai_draft_list
   Last:
     sys_journal_field_list   (messages between reporter and investigator)

3. Connect Azure OpenAI again, or set x_snc_financial_0.ai.enabled to false
   to run with AI off.

KNOWN LIMITS OF THIS BACKUP
- The uploaded evidence files are not inside the data files. Only each
  file's name and fingerprint is. The files are in "4 Test evidence files".
- Users, groups and role assignments (test.reporter, test.investigator and
  so on) must be created again on the new instance.
- The restore has not been tested yet.

All case data is made up. Do not share these files publicly:
they may contain AI connection details.
