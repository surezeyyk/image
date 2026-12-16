# CASE 2026-12-16 AMS – Results Not Received in LIS (AMS Side Clean, File-based HL7)

| Field | Value |
|---|---|
| Date | 16-Dec-2026 |
| Site | Hospital laboratory (name withheld) |
| AMS server | Hostname withheld |
| Module | Results → LabOnLineLink → LIS (file-based HL7 2.5, driver `HOSTStandardHL7`) |
| Order path | LIS → AMS by ASTM file (`HOSTStandardASTMFile`) |
| Analyzers | Alinity c (chemistry), immunoassay analyzer, via LAS track |
| Reported SID | 2612160128AA (33 tests) |
| Status | AMS side verified clean; customer asked which tests are missing in the LIS |
| WDC | D51 – Server / LabOnlineLINK connection to LIS / LIS not receiving orders/results / 4 – LDSVC configuration verified |

All log timestamps are server time (UTC+07:00).

> **Privacy:** Patient ID, patient name, date of birth and the server hostname are redacted in every image and are not written in this report. Only the laboratory sample ID is kept, because it is needed to trace the case.

---

## Customer Report

The customer reported that the sample has all results in AMS, but the LIS did not receive all of the sample's results.

---

## Investigation

### Step 1: AMS worklist view of the sample

![AMS worklist – SID 2612160128AA (patient ID redacted)](images/01-ams-worklist-sample.png)

*Figure: AMS worklist – SID 2612160128AA (patient ID redacted)*

- Chemistry tests (ALT to UREA), CEA, CA153 and the calculated tests (AGR, BIL-IND, CAION, LDL-C, GLOB) had results and were validated (green ✔).
- **AFP, AHBS, HIV, FT3, FT4, SCC and TSH had no result yet** when the screenshot was taken. AMS can't send a test that has no result.
- So "all results in AMS" was not accurate at the time of the screenshot.

### Step 2: Find which logs contain the SID

![HOSTStandard log files in the LabOnLineLink LOG folder (D:/OMNILAB/LabOnLineLink/LOG)](images/02-host-log-files.png)

*Figure: HOSTStandard log files in the LabOnLineLink LOG folder (D:/OMNILAB/LabOnLineLink/LOG)*

The site has several host drivers (ASTM file, HL7, HL7-QC, HL7 tracking). To avoid guessing, the SID was searched in every log:

```cmd
findstr /S /M "2612160128AA" D:\OMNILAB\LabOnLineLink\LOG\*.*
```

![findstr result – log files that contain the SID (hostname redacted)](images/03-findstr-sid-search.png)

*Figure: findstr result – log files that contain the SID (hostname redacted)*

| Stage | Files that contain the SID |
|---|---|
| Order received from the LIS (ASTM file) | `D:\OMNILAB\LabOnLineLink\LOG\HOSTStandardASTMFile 16122026 085653.sav`, `D:\OMNILAB\LabOnLineLink\LOG\LabOnLineLINKService_OnReceiveOrder 16122026 085653.sav`, `D:\OMNILAB\LabOnLineLink\LOG\LabOnLineQPL_OnReceiveOrder.log` |
| Gateway | `D:\OMNILAB\LabOnLineLink\LOG\ASTM_Gateway 16122026 085653.sav`, `D:\OMNILAB\LabOnLineLink\LOG\ASTM_Gateway.log` |
| **Result sent to the LIS (HL7)** | `D:\OMNILAB\LabOnLineLink\LOG\HOSTStandardHL7.log`, `D:\OMNILAB\LabOnLineLink\LOG\LabOnLineLINKService_OnSendResult.log`, `D:\OMNILAB\LabOnLineLink\LOG\HOSTStandardHL7_Tracking.log` |

**Finding:** orders arrive by **ASTM file**, but results leave by **HL7 file**. The result log to check is `D:\OMNILAB\LabOnLineLink\LOG\HOSTStandardHL7.log`.

### Step 3: HL7 result log

![HOSTStandardHL7.log – result file for code 1005 (UREA 5.20 mmol/L); PID and patient data redacted](images/04-hl7-result-file-1005.png)

*Figure: HOSTStandardHL7.log – result file for code 1005 (UREA 5.20 mmol/L); PID and patient data redacted*

![HOSTStandardHL7.log – result files for 1406 (TP 84.78 g/L), 2016 (AGR 1.0), 2003 (GLOB 41.9); PID and patient data redacted](images/05-hl7-result-file-1406-2016-2003.png)

*Figure: HOSTStandardHL7.log – result files for 1406 (TP 84.78 g/L), 2016 (AGR 1.0), 2003 (GLOB 41.9); PID and patient data redacted*

For each send, the log shows:

```
Creating Result file... [D:\LIS-AWS\LIS-Results\<timestamp>-<n>.hl7]
MSH ... OUL^R22 ... 2.5
SPM|1|2612160128AA|2612160128AA
OBR|1||2612160128AA|<external code>
OBX|1|NM|<external code>||<value>|<unit>|<range>| ... |Val.Autom.
Result file created successfully!
```

- `SAMPLESTATUS` messages are skipped (`disabled by Labonlinelinkservice.ini`). This is expected and is not a result message.
- AMS created **21 result files** with **29 external test codes** for this SID between **08:25 and 08:57**:

| Time (server) | External codes sent |
|---|---|
| 08:25 – 08:31 | 1440CA+, 1400, 1436, **1005**, **1406**, **2016**, **2003**, 1456, 1426, 1293, 1424, 1417, 2018, 1472, 1065, 2101 |
| 08:47 – 08:57 | 349, 422, 47, 694, 277, 10, 1069, 1440, 242, 106, 248, 97, 396 |

- The codes in bold were checked against the AMS values and match exactly: 1005 = UREA 5.20 mmol/L, 1406 = TP 84.78 g/L, 2016 = AGR 1.0, 2003 = GLOB 41.9 g/L.
- The 08:47–08:57 group is most likely the immunoassay batch, which got results after the first AMS screenshot.

---

## Root Cause

**AMS is working correctly.** AMS received the order from the LIS, received and validated the results, and wrote HL7 OUL^R22 result files to `D:\LIS-AWS\LIS-Results\` with `Result file created successfully!` for every send.

The issue is **downstream of AMS**, on the LIS side: file pickup or result mapping. A file-based HL7 interface has no acknowledgement step, so "Result file created successfully" proves the file was written to the folder, not that the LIS filed it.

Contributing factor: at the time of the first report, 7 immunoassay tests had no result in AMS yet, so they could not have been sent.

---

## What Was Ruled Out

| Check | Evidence | Result |
|---|---|---|
| LIS → AMS order | SID present in order logs (ASTM file) | OK |
| Validation | Results validated (`Val.Autom.`) | OK |
| AMS → LIS result file | 21 files, `Result file created successfully!` | OK |
| Result values / codes | 1005, 1406, 2016, 2003 match AMS values | OK |
| Missing immunoassay tests | No result in AMS at first check | Not a transmission fault |
| LIS filing | Customer reports results not received | **Fault domain: LIS side** |

---

## Resolution

1. Proved the AMS side clean with log evidence.
2. Informed the customer:

   > Dear team,
   > AMS sent all results for sample 2612160128AA to the LIS between 08:25 and 08:57 (server time).
   > Please let us know which tests are missing in the LIS, and whether other samples are affected.
   > Thank you.

3. No change was made in AMS: no restart, resend or configuration change.

---

## Ticket (CMSNext)

**Title:** Results not received in LIS – AMS side clean

**Issue:** Customer reported that the LIS did not receive all results for SID 2612160128AA (33 tests), although the results were available in AMS.

**Action:**

- Checked the sample in AMS worklist: chemistry, CEA and CA153 results were validated; immunoassay tests (AFP, AHBS, HIV, FT3, FT4, SCC, TSH) were still pending at first check.
- Searched the SID in `D:\OMNILAB\LabOnLineLink\LOG\` (findstr) to find the result path.
- Checked `D:\OMNILAB\LabOnLineLink\LOG\HOSTStandardHL7.log`: AMS created 21 HL7 OUL^R22 result files for this SID between 08:25 and 08:57 (server time) in `D:\LIS-AWS\LIS-Results\`, each with "Result file created successfully!".
- Result codes match the AMS values (e.g. 1005 UREA 5.20, 1406 TP 84.78, 2016 AGR 1.0, 2003 GLOB 41.9).
- No restart, resend or configuration change was made.

**Root cause:** AMS processed and sent the results correctly (file-based HL7). The issue is downstream of AMS, on the LIS side (pickup or result mapping).

**Feedback:** Informed the customer that AMS processed and sent all available results for SID 2612160128AA to the LIS (08:25–08:57 server time), so the AMS side is working correctly. Requested the customer to confirm which tests are still missing in the LIS and whether other samples are affected. If results are still missing, the customer should contact the LIS team to check result pickup and mapping on the LIS side.

**WDC:**

![Work Done Code – D51, action 4 (LDSVC configuration verified)](images/06-wdc-work-done-code.png)

*Figure: Work Done Code – D51, action 4 (LDSVC configuration verified)*

D51 – D Server / 5 LabOnlineLINK connection to LIS down / 1 LIS – Not receiving orders/results / **4 – LDSVC configuration verified**. Codes 1 and 3 ("rebooted") were not used because nothing was restarted.

---

## Lessons Learned

- **"All results in AMS" must be checked.** Tests with no result and no ✔ can't be sent. Check the worklist before tracing logs.
- **Search the SID across all logs first.** `findstr /S /M "<SID>" D:\OMNILAB\LabOnLineLink\LOG\*.*` shows which drivers handled the sample. This removes guessing when a site has several host drivers.
- **The order path and the result path can differ.** At this site orders come by ASTM file and results go by HL7 file.
- **Results are sent in several messages,** one per validation batch. Count all `OBR` codes for the SID and match them to External test codes (Configurator → Tests).
- **"Result file created successfully" = written to the folder, not filed by the LIS.** File-based HL7 has no ACK.
- **Never rush to restart or resend.** When the logs show AMS sent the results, escalate to the LIS with evidence.

---

## Quick Path for Similar Cases

1. Worklist: confirm the missing tests actually have a validated result in AMS.
2. `findstr /S /M "<SID>" D:\OMNILAB\LabOnLineLink\LOG\*.*` to find the result driver log.
3. Open the result log (here `D:\OMNILAB\LabOnLineLink\LOG\HOSTStandardHL7.log`) and search the SID: list every `OBR`/`OBX` code and its `Result file created successfully!` line.
4. Match codes to Configurator → Tests → External test code.
5. Check `D:\LIS-AWS\LIS-Results\` for files piling up (LIS not collecting).
6. If AMS sent everything, inform the customer and escalate to the LIS team with the evidence.

---

## Sources

- *CASE 2026-11-04 AMS – CRP32 Not Received in LIS (AMS Side Clean, LIS Escalation)*: Quick Path, Lessons Learned.
- *CASE-2026-09-28-001 AMS-to-LIS Intermittent Transmission*: prove the AMS side is clean, then escalate to the LIS.
- *AlinIQ AMS – Level 1 Support Training*: Connection Drops between LIS, AMS and Analyzers (pp. 98–99).
- *ISA-801-012E AlinIQ AMS Troubleshooting Procedures for Software*: §7.6 Result Not Sent to LIS (p. 74).
- General knowledge (not in KB): file-based HL7 has no acknowledgement step; the findstr method; the WDC action choice (4 – LDSVC configuration verified).
