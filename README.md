# CE-23671: Flextrades Voicebot Analytics Investigation

## Problem Statement

**JIRA Issue:** [CE-23671](https://sensehq.atlassian.net/browse/CE-23671)

The Analytics dashboard for the voicebot was not populating data correctly. The following fields were showing as empty or unknown:
- Candidate Name
- Journey & Touchpoint Name
- User Sentiment
- Call Completion Status
- Disconnect Reason
- Call Duration

**Voicebot Name:** `Flextrades_post_application_bot`

### Reported Issues

**Issue 1: Empty Analytics Dashboard**

![Analytics Dashboard showing empty fields](https://github.com/user-attachments/assets/a808ce6d-6cd5-4e1c-ab73-561a9c34107a)

The dashboard shows multiple records with no populated data for key fields.

**Issue 2: Unknown User Sentiment**

![Transcript showing unknown sentiment](https://github.com/user-attachments/assets/52a18279-22a8-4a2f-90d8-1957578740d9)

Post-call transcripts were showing "User sentiment is unknown" instead of actual sentiment analysis.

---

## Investigation Process

### Step 1: Access Voiceflow Testing Environment

1. Log into **Agency** in Flextrades (through admin dashboard)
2. Navigate to **Voiceflow**
3. Select the bot: `Flextrades_post_application_bot`
4. Initiate test call in Voiceflow

### Step 2: Inspect Network Calls

1. Open browser DevTools (`Cmd + Shift + C` on Mac, `Ctrl + Shift + C` on Windows)
2. Go to **Network** tab
3. Switch to **Preview** section
4. Look for the `records` dropdown
5. Expand the candidates array (indices: 0, 1, 2, etc.) where table data wasn't populating

![Network inspection showing call records](https://github.com/user-attachments/assets/0fffc987-cf21-45e3-9fe6-e78f4f9eeab7)

### Step 3: Extract Call ID

From the network preview, locate and copy the **ID** field (found below `event_id`).

**Example ID:** `14941758967867550242`

### Step 4: Query Database

1. Connect to **sense_flextrades** (agency name) through **Sequel Ace** and cluster through **SDM**
2. Run the following queries:

```sql
-- List all databases
SHOW databases;

-- Query specific call record
SELECT * 
FROM voice_ai_call 
WHERE id = 14941758967867550242 
ORDER BY time_created DESC;
```

![Database query results](https://github.com/user-attachments/assets/f89f6e47-c65d-46e6-a6f4-c379a8d0dac1)

### Step 5: Extract Source ID

From the query results, copy the **source_id** value.

### Step 6: Verify in Retell

1. Navigate to **Retell** platform
2. Go to **Call History**
3. Filter by **Call ID**
4. Paste the **source_id** from Step 5
5. Review the call transcript

---

## Root Cause Analysis

After reviewing the transcript in Retell, it was discovered that the reporter (Muglilan) was testing through **web calls** rather than actual phone calls.

<img width="3456" height="1912" alt="image" src="https://github.com/user-attachments/assets/156d1979-6d1e-4716-a771-9666037a95cc" />


### Key Finding

**Web calls initiated for testing purposes do not populate the analytics dashboard.** This is expected behavior because:

1. The Create Web Call API passes web calls without associated candidate/journey data
2. Test web calls are not meant to appear in production analytics
3. This prevents test data from polluting actual reporting metrics

---

## Resolution

### Final Determination

**This is NOT a bug** - it is expected behavior.

The empty records in the voice transcripts were **test web calls** initiated for testing purposes. Since these were test calls without associated candidate data, they do not (and should not) populate the actual dashboard.

### Technical Explanation

Currently, in the **Create Web Call API**, we pass web calls without any associated data. This is intentional to separate:
- **Production calls** (with full candidate/journey data) → Populate dashboard
- **Test web calls** (without candidate data) → Do not populate dashboard

---

## Conclusion

**Status:** **CLOSED**

The reported issue was not a system malfunction but rather a misunderstanding of how test web calls behave in the system. The analytics dashboard is working as designed — it only displays actual production calls with associated candidate data, not test web calls.

### Recommendation

When testing voicebot functionality, be aware that:
- Web calls initiated through the testing interface will NOT appear in analytics
- To verify dashboard population, use actual phone calls or calls with proper candidate context
- Test calls serve a different purpose and are intentionally excluded from production reporting

---

## Related Documentation

- JIRA Ticket: [CE-23671](https://sensehq.atlassian.net/browse/CE-23671)
- Voicebot: `Flextrades_post_application_bot`
- Database: ACE Connect Sense Multi-entity DB
- Table: `voice_ai_call`

---

**Investigated by:** Development Team  
**Date Resolved:** [Add date]  
**Priority:** High (resolved)
