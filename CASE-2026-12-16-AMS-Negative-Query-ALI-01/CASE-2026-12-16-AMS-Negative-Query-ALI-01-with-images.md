# CASE 2026-12-16 – Negative Query on Alinity ci (ALI-01) for 4 Serology Samples

| Field | Value |
|---|---|
| Case type | Analyzer host query: **negative query** (no work order returned to the analyzer) |
| Product | AlinIQ AMS rel. 3.04, DB version 16.3.4 |
| Analyzer | Alinity ci-series, AMS connection **ALI-01**, active worklist **SERO** |
| Tests ordered | HBsAg, Anti-HCV, HIV (unit S/CO) |
| Affected samples | 3026166630, 3026166608, 3026166363, 3026165486 |
| Country / region | Malaysia (UTC+08:00) |
| Site | Government hospital, serology laboratory (name withheld) |
| Site OCN | `OCN59xx-xxx-xx` (masked) |
| Date | 16 Dec 2026 |
| Reported | 10:15, by the lab in the site support group chat |
| Session window | 10:22:03 to 10:24:46 (2 min 43 s) |
| Access method | TeamViewer → colleague's workstation → TeamViewer → AMS server |
| Performed by | Mohammad (Abbott ITS, AMS support) |
| Status at end of recording | **First review done, root cause not yet confirmed in the logs.** No configuration was changed |

> **Privacy note.** No patient data appears in this report. In all screenshots the patient name, patient ID, date of birth and physician are blurred. The server name and IP, remote-access IDs and passwords, colleague names and chat-group content are masked or left out. Frames showing the engineer's own desktop, remote-access credentials or chat applications are excluded from the picture set. Sample IDs are kept because they are the lab's work references; they do not identify a patient on their own.

---

## 1. Summary

At 10:15 the lab reported that the Alinity ci gave a **negative query** for four serology samples. A negative query means the analyzer asked AMS for the sample's work order and got no tests back.

In AMS, all three samples that were opened (3026165486, 3026166363, 3026166608) **do now hold an order** for HBsAg, Anti-HCV and HIV:

- no result
- no previous result
- **no progress-status arrow**, so the tests were never downloaded to the analyzer

The fourth sample (3026166630) is in the same worklist block (seq. 859) with the same status. AMS services were all running.

The most useful clue is the **Sample generation** time:

| Sample | Seq. | Request date/time | **Sample generation in AMS** |
|---|---|---|---|
| 3026165486 | 856 | 16/12 09:17 | **16/12 10:21:28** |
| 3026166608 | 858 | 16/12 06:11 | **16/12 10:21:28** |
| 3026166363 | 855 | 15/12 17:39 | **16/12 10:19:25** |
| 3026166630 | 859 | not opened in the recording | — |

All the generation times are **after the 10:15 report**, and they are hours, or a day, after the request time. This means the sample records were created in AMS **after** the analyzer had already queried them.

**Working conclusion (to be confirmed in the logs):** when the Alinity scanned these tubes, the orders were not yet in AMS, so AMS had no tests to send and the analyzer showed a negative query. The orders arrived from the LIS late, or were resent, at 10:19–10:21. Now that they are in AMS and still undownloaded, **reloading the tubes on the Alinity should download the tests.**

---

## 2. Step-by-step: what was done

### Step 1: Connected to the AMS server (10:22:03–10:22:35)
Connected through the nested TeamViewer session to the AMS server desktop and started the AMS client. AMS loaded at 10:22:35.

![AMS server desktop through the remote session (names masked)](images/key/fig01_remote_session_ams_server.jpg)

*Figure: AMS server desktop through the remote session (names masked)*

### Step 2: Checked the ALI-01 worklist overview (10:22:39)
General status → **ALI-01**, active worklist **SERO**. Dashboard counts:

| All samples | With results | Validated | Closed | Downloaded | To be validated | Blocked | TAT alarms | QCs | Not processed |
|---|---|---|---|---|---|---|---|---|---|
| 838 | 578 | 575 | 567 | 643 | 1 | 1 | 0 | 16 | 191 |

The QC indicator has a red dot (a QC event is pending). This is not linked to the query problem.

![ALI-01 / SERO worklist overview](images/key/fig02_ali01_worklist_dashboard.jpg)

*Figure: ALI-01 / SERO worklist overview*

### Step 3: Checked the AMS services (10:22:41)
Opened **Services status**. Every service reported a fresh timestamp (10:22:37–10:22:41): LVWRTB, LabOnlineLink ASTM_Gateway, HOSTStandardASTM FileTransfer / Order / Result, LdSvc_sa EXPORT / IMPORT / ORGANIZER. The status bar shows Services, LOG and QC as green.

- **Result:** the LIS link services and the import service were running at the time of the check.

![Services status: all LIS and import services active (patient data blurred)](images/key/fig03_services_status.jpg)

*Figure: Services status: all LIS and import services active (patient data blurred)*

### Step 4: Opened Worklist detail and found the samples (10:22:55–10:23:20)
Worklist detail → SERO → All samples. The reported samples sit together at **seq. 855–859**:

- Status **C**, no flags, RuNr 0.
- **No progress-status arrow.** By comparison, neighbouring samples 851, 853 and 854 do have the arrow.

![Sample list: reported SIDs at seq. 855–859 with no download arrow](images/key/fig04_sample_list_negative_query_sids.jpg)

*Figure: Sample list: reported SIDs at seq. 855–859 with no download arrow*

### Step 5: Reviewed each sample (10:22:55–10:24:12)
For **3026165486**, **3026166363** and **3026166608**:

- Tests **HBsAg, Anti-HCV, HIV** are present, with result empty, unit S/CO and **Prev. result empty**.
- The Patient comment box is ticked. Sample, Request and Test comments are not ticked.
- **Sample generation** was 10:19–10:21 today (see the table in section 1).

Snipping Tool captures of the test panels were taken and shared with the lab as evidence.

![3026165486: order present, no result, generated 10:21:28](images/key/fig05_sample_3026165486.jpg)

*Figure: 3026165486: order present, no result, generated 10:21:28*

![3026166363: order present, no result, generated 10:19:25](images/key/fig06_sample_3026166363.jpg)

*Figure: 3026166363: order present, no result, generated 10:19:25*

![3026166608: order present, no result, generated 10:21:28](images/key/fig07_sample_3026166608.jpg)

*Figure: 3026166608: order present, no result, generated 10:21:28*

### Step 6: End of recording (10:24:46)
The recording stopped after the review. No log was opened and nothing was changed.

---

## 3. Analysis

| Check | Evidence | Result |
|---|---|---|
| AMS services / LIS link | All services active, timestamps current | OK at 10:22 |
| Orders in AMS now | HBsAg / Anti-HCV / HIV present on all opened SIDs | Present **now** |
| Downloaded to the analyzer? | No progress arrow on seq. 855–859 | **Never downloaded** |
| When the orders reached AMS | Sample generation 10:19–10:21, after the 10:15 report | **Late arrival** (main suspect) |
| "Known reactive" download rule | Prev. result empty, no test comment ticked | Unlikely, but confirm in the rule log |
| Test mapping | Same three tests download fine for other samples (arrows on 851/853/854) | Unlikely |

**Most likely cause:** the orders were missing from AMS when the Alinity queried, because the LIS sent them late or resent them. **Not yet ruled out:** an analyzer query that never reached AMS, or a download rule removing the channels. Both are covered by the confirmation steps below.

---

## 4. Next steps (all safe and read-only, apart from reloading the tubes)

1. **Confirm when the orders arrived.** Open `D:\OMNILAB\LabOnlineLink\Log\HostOmniLabOrder.log` (the drive letter and file name can vary by site) and search each SID. Note the `RX … O|1|<SID>||^^^HBSAG…` time and `AssignDataToAMS: [OK]`. An arrival at about 10:19–10:21 confirms the late order.
2. **Confirm when the analyzer queried.** Open the ALI-01 driver log in `D:\OMNILAB\EXE\LOG\`. The exact path is in Configurator → Analyzer ALI-01 → Communication → Analyzer logfile path. Search the SID for `QBP^Q11` and check the query time against step 1. A query before the order arrival is the proof.
3. **Rule out the download rule.** In `D:\OMNILAB\EXE\LOG\LAB_QPLMGR_DWNL_ALI-01.log`, search each SID for `DeleteChannel` or "Known Reactive Case". No hit means the rule was not involved.
4. **Fix:** ask the lab to **reload / rescan the four tubes** on the Alinity. Check that the progress arrow appears and that `OML^O33` with `TestCnt: 3` shows in the driver log.
5. **If the orders arrived late:** pass it to the LIS team with the receipt times from step 1, so they can look at the delay. It affected samples from 15/12 17:39 and 16/12 06:11 and 09:17.

**Suggested reply to the lab:**
> The orders for these 4 samples only reached AMS at 10:19–10:21 today, after the tubes had been scanned, so the analyzer got an empty answer. The orders are in AMS now. Please reload the tubes on the Alinity and they will be programmed. We are checking with LIS why the orders arrived late.

---

## 5. Recording metadata analysis

| Item | Value / finding |
|---|---|
| Capture tool | Screen-capture recorder v1.0.22, OpenCV 4.13 ready, OCR ready |
| Duration | 2 min 43 s (10:22:03–10:24:46) |
| Frames | 46 images (captured at 1920×1200, saved at 960×600 WebP) and 13 recognised full-resolution screens |
| Interactions | 6 left-clicks, about 136 keystrokes (short coordination messages, not related to AMS) |
| Screens recognised | Remote desktop, AMS main, Worklist detail, Services status, Snipping Tool, chat application |
| Session fields | Name "sero". `ProblemStatement`, `Symptoms`, `RootCause`, `Resolution`, `Validation`, `Tags`, `WorkDoneCodes` all **empty**. `ReviewStatus` = Draft. Category = `10_Misc_Unclassified` |
| Privacy | The raw recording shows the **engineer's own remote-access ID and password**, patient names, DOBs and IDs in the Worklist detail, and two frames of the site chat group with names and phone numbers. **Do not share the raw archive.** The picture set in this package is redacted |

**Suggested values for the empty session fields**

- **Problem statement:** Alinity ci (ALI-01) negative query for 4 SERO samples (HBsAg / Anti-HCV / HIV).
- **Category:** Analyzer host query / LIS order timing.
- **Root cause (provisional):** Orders reached AMS after the analyzer query (sample generation 10:19–10:21).
- **Resolution:** Reload the tubes after confirming the orders are in AMS. Escalate the order delay to the LIS team.
- **Validation:** Progress arrow present, `OML^O33 TestCnt: 3` in the ALI-01 driver log, results received.
- **Tags:** `negative-query`, `Alinity-ci`, `ALI-01`, `SERO`, `LIS-order-delay`, `host-query`.

---

## 6. Picture set

- `images/key/`: the 7 report figures, redacted.
- `images/all_frames/`: every relevant frame of the session in time order (30 frames), redacted. Desktop, credential, chat and zoomed click frames are excluded.

---

*Report generated from the session recording. Customer and patient identifiers are masked.*
