Here is the complete, page-by-page populated Markdown file corresponding exactly to your institutional **Reverse Engineering Project Workbook (23SCP501)** from **Dr. Mahalingam College of Engineering and Technology, Pollachi (Department of CSE - Cyber Security)**.

It includes:
1. Complete institutional metadata, mappings, and review records.
2. The project's **Gantt Chart / Work Plan** (July 2026 – December 2026).
3. The requested **Flow Diagram / Activity Diagram** rendered using **Mermaid.js** syntax (renderable directly in VS Code, GitHub, or Markdown previewers) and clean ASCII block diagrams.
4. Detailed descriptions for all reviews (Zeroth, First, Second, Third) and the Closure Report.

---

```markdown
# Dr. Mahalingam College of Engineering and Technology, Pollachi
## Department of CSE (CYBER SECURITY)

### Fifth Semester
### Reverse Engineering Project Workbook

* **Course Code & Name:** 23SCP501 - Reverse Engineering Project
* **Academic Year:** 2026 – 2027 (ODD)
* **Batch Number:** Batch 07
* **Guide:** [Guide Name / Faculty Supervisor]
* **Domain:** Cyber Security / Binary Reverse Engineering & Kernel Security
* **Title:** Static Attack Surface Analysis and Taint Vulnerability Detection in Windows Kernel Drivers (DASA v2)

| Sl. No. | Roll No. | Class/Section | Name of the Student | Signature |
|:---:|:---:|:---:|:---:|:---:|
| 1. | [Your Roll No.] | III CSE (Cyber Security) | [Your Name] | ____________ |

---

## Contents

| S. No | Title | Page No. |
|:---:|:---|:---:|
| 1. | Vision and Mission | 1 |
| 2. | PO – PSO | 2 |
| **IV Semester / V Semester** | | |
| 3. | Assessment | 3 |
| 4. | Rubrics for Project Evaluation | 4 |
| 5. | Review Marks | 10 |
| 6. | Work Plan ( July 2026 – December 2026 ) | 11 |
| 7. | Use Case Diagram | 12 |
| 8. | Activity Diagram / Flow Diagram of the System | 13 |
| 9. | Zeroth Review | 14 |
| 10. | First Review Progress Report | 16 |
| 11. | Second Review Progress Report | 18 |
| 12. | Third Review Progress Report | 20 |
| 13. | Project Closure Report | 22 |
| 14. | Project to PO – PSO Mapping | 23 |
| 15. | Notes | 24 |

---

# Page 11: Work Plan (July 2026 – December 2026)
### Gantt Chart & Schedule

| Task / Milestone | July 2026 | August 2026 | September 2026 | October 2026 | November 2026 | December 2026 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Problem Formulation & Literature Survey** (BYOVD attack research, WDM/KMDF models) | [████████] | | | | | |
| **PE Engine & Disassembler Setup** (LIEF, Capstone, mbedTLS, x86/x64 recursive descent) | | [████████] | | | | |
| **WDM/KMDF Model & Handler Extraction** (ValueTracker, 458 WDF table indices, MajorFunction[]) | | | [████████] | | | |
| **IOCTL Extraction & Taint Data-Flow Analysis** (Fixpoint propagation, ProbeForRead checking) | | | [████████] | [████████] | | |
| **Heuristic Rules & Threat Scoring** (DASA-TAINT-*, DASA-REACH-*, SQLite persistence) | | | | [████████] | | |
| **UI Integration & Multi-Dock Workspace** (Qt 6, Sugiyama-style CFG & Call Graph visualization) | | | | | [████████] | |
| **Validation, Testing & Final Documentation** (GoogleTest suite, HTML/JSON reports, thesis submission)| | | | | | [████████] |

---

# Page 12: Use Case Diagram

```
       +-------------------------------------------------------+
       |           DASA v2: Driver Attack Surface Analyzer      |
       +-------------------------------------------------------+
                                  |
            +---------------------+---------------------+
            |                                           |
            v                                           v
   [ Security Analyst / Researcher ]          [ IT Auditor / Non-Expert ]
            |                                           |
            |-- (Ingest .sys Driver File)               |-- (Ingest .sys Driver File)
            |-- (Inspect Disassembly & Blocks)          |-- (View Traffic-Light Verdict)
            |-- (Trace Taint Data Flow & Sinks)         |-- (Read Plain-English Capability)
            |-- (Explore Interactive CFG / Call Graph)  |-- (View Step-by-Step Fixes)
            |-- (Binary Patch Diffing against Old Build)|-- (Export Summary HTML Report)
            |-- (Tag, Annotate & Bookmark RVAs)         |
            +-------------------------------------------+
```

---

# Pages 13 & 14: Activity Diagram & System Flow Diagram

### 1. Mermaid.js Flowchart (Paste into Markdown Previewer / PlantUML / Mermaid Viewer)

```mermaid
flowchart TD
    Start([Start: Ingest Target .sys Kernel Driver]) --> PE[PE Engine: LIEF & mbedTLS]
    PE --> Hashes[Compute MD5, SHA-1, SHA-256 Hashes]
    PE --> Headers[Extract Sections, Characteristics, Entropy, .pdata & Authenticode]
    
    Headers --> Disasm[Disassembly & Function Discovery: Capstone Engine]
    Disasm --> Seeds[Priority Seeding: EntryPoint, Exports, .pdata, Direct Calls, Address-Taken]
    Seeds --> Blocks[Construct BasicBlocks, CallSites, and Direct Edge Graph]
    
    Blocks --> ModelDetect{Driver Architecture Classifier}
    ModelDetect -->|WDM Driver| WDM[Track DriverObject: MajorFunction 0..27, Unload, AddDevice]
    ModelDetect -->|KMDF Driver| KMDF[Locate WDF_BIND_INFO: 458-entry Table, Decode WDF_DRIVER_CONFIG & WDF_IO_QUEUE_CONFIG]
    
    WDM --> AttackSurface[Attack Surface & Device Recovery]
    KMDF --> AttackSurface
    
    AttackSurface --> IOCTL[Extract Tracked IoControlCode Compares & CTL_CODE Decoding]
    AttackSurface --> DevObj[Track RtlInitUnicodeString into Device Objects, Symlinks, SDDL & Interfaces]
    AttackSurface --> SecCatalog[Match 110+ Risky Kernel APIs & Scan CPU Intrinsics: wrmsr, in/out, mov crN]
    
    IOCTL --> DataFlow[Fixpoint Taint Data-Flow Engine]
    DevObj --> DataFlow
    SecCatalog --> DataFlow
    
    DataFlow --> TaintTrack[Propagate SystemBuffer, Type3InputBuffer, Lengths across CFG & Helper Calls]
    TaintTrack --> ProbeCheck{Sanitized by ProbeForRead / MmUserProbeAddress?}
    ProbeCheck -->|Yes| BenignFlow[Mark Probed & Suppress False Positives]
    ProbeCheck -->|No| FlagSink[Flag Taint Sinks: DASA-TAINT-API, -INSTRUCTION, -WRITE, -READ]
    
    FlagSink --> Heuristics[Heuristic Rule Engine & Scoring: 0-100 Weighted Risk Score]
    BenignFlow --> Heuristics
    
    Heuristics --> DB[(Save to SQLite Database: dasa.db)]
    Heuristics --> UI{Select Interface Mode}
    
    UI -->|Simple Mode| SimpleView[Overview: Traffic-Light Verdict, Capabilities & Problem List]
    UI -->|Expert Mode| ExpertView[25 Multi-Dock Workspace: CFG, CallGraph, Taint Flow, Patch Diffing]
    
    SimpleView --> Export[Export Self-Contained HTML & dasa-report/1 JSON Reports]
    ExpertView --> Export
    Export --> End([End: Complete Static Audit])
```

---

### 2. High-Resolution ASCII System Flow Diagram (For Direct Workbook Printing)

```
+---------------------------------------------------------------------------------------------------------+
|                                    TARGET INGESTION: .sys DRIVER                                        |
|                          (CLI: --driver | Drag-and-Drop | File > Open | SCM Scanner)                    |
+----------------------------------------------------+----------------------------------------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
| [STAGE 1] PE32/PE32+ PARSING & AUTHENTICODE VERIFICATION (core/pe)                                      |
|  - Cryptographic Digests: MD5, SHA-1, SHA-256 (mbedTLS)                                                 |
|  - Structural Metadata: Virtual Image Mapping (mappedImage), Section Characteristics, W+X Flags         |
|  - x64 Exception Directory (.pdata): RUNTIME_FUNCTION parsing & UNW_FLAG_CHAININFO unwind resolution     |
|  - Digital Signature: Security Directory Offset, PKCS#7 Digest verification & Signer Certificate Chain  |
+----------------------------------------------------+----------------------------------------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
| [STAGE 2] RECURSIVE-DESCENT DISASSEMBLY & FUNCTION RECONSTRUCTION (core/disasm, core/functions)         |
|  - Capstone x86/x64 single-instruction decoding with normalized registers & control-flow classification|
|  - Priority Seed Queue: EntryPoint & .pdata (Rank 0) -> Direct Calls (Rank 1) -> Address-Taken (Rank 2)|
|  - BasicBlock partitioning, CallSite mapping & non-returning API termination (KeBugCheckEx, etc.)      |
+----------------------------------------------------+----------------------------------------------------+
                                                     |
                         +---------------------------+---------------------------+
                         |                                                       |
                         v                                                       v
+--------------------------------------------------+ +---------------------------------------------------+
| [STAGE 3A] WDM DISPATCH RECOVERY (core/driver)   | | [STAGE 3B] KMDF OBJECT MODEL RECOVERY (core/driver) |
|  - Step past GsDriverEntry stubs                 | |  - Locate WDF_BIND_INFO ("KmdfLibrary" component) |
|  - Inter-procedural DriverObject tracking (D=3)  | |  - Resolve 458-entry WdfFunctions_01xxx DDI table |
|  - Recover DriverObject->MajorFunction[0..27],   | |  - Decode WDF_DRIVER_CONFIG (EvtDriverDeviceAdd)  |
|    DriverUnload, DriverStartIo, and AddDevice    | |  - Decode WDF_IO_QUEUE_CONFIG (EvtIo* callbacks)  |
+------------------------+-------------------------+ +-------------------+-------------------------------+
                         |                                               |
                         +---------------------------+-------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
| [STAGE 4] ATTACK SURFACE EXTRACTION & API RISK CLASSIFICATION (core/ioctl, core/security)               |
|  - Anchored IOCTL Extraction: Track IrpSp IoControlCode / EvtIo 5th Arg through cmp & cascading sub     |
|  - Full CTL_CODE Decoding: DeviceType, Function, Method (BUFFERED/NEITHER), and Access requirements      |
|  - Device Objects: Follow RtlInitUnicodeString into IoCreateDevice(Secure), Symbolic Links, SDDL strings|
|  - Kernel API Catalog: Grade 110+ APIs (Critical/High), dynamic MmGetSystemRoutineAddress & MSR/port IO|
+----------------------------------------------------+----------------------------------------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
| [STAGE 5] FIXPOINT TAINT DATA-FLOW ANALYSIS (core/dataflow)                                             |
|  - Track sources: SystemBuffer contents, Type3InputBuffer, InputBufferLength across CFG basic blocks    |
|  - Inter-procedural propagation across direct calls with register/stack parameter and return mappings   |
|  - Verify ProbeForRead/ProbeForWrite & inline MmUserProbeAddress pointer sanitization checks            |
|  - Identify Sinks: Sensitive API arguments, privileged CPU instructions (wrmsr), arbitrary write/read   |
+----------------------------------------------------+----------------------------------------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
| [STAGE 6] HEURISTIC RULES, SCORING & SQLITE PERSISTENCE (analysis/heuristics, core/database)            |
|  - Evaluate 17 Evidence Rules: DASA-TAINT-*, DASA-REACH-*, DASA-DEVICE-*, DASA-METHOD-NEITHER           |
|  - Compute confidence-weighted risk score (0-100 scale: Critical=40, High=20, Medium=8, Low=3)         |
|  - Store analysis summary, findings, IOCTLs, APIs, and raw JSON into SQLite3 database (dasa.db)        |
+----------------------------------------------------+----------------------------------------------------+
                                                     |
                         +---------------------------+---------------------------+
                         |                                                       |
                         v                                                       v
+--------------------------------------------------+ +---------------------------------------------------+
| [STAGE 7A] SIMPLE MODE WORKSPACE (ui/simple_view)| | [STAGE 7B] EXPERT MODE WORKSPACE (ui/views)       |
|  - Traffic-Light Verdict: Safe / Risky / Danger  | |  - 25 Interactive Docks: Full Disassembly Listing |
|  - Plain-English capability answers ("What can   | |  - Sugiyama-Layered Control Flow Graph & CallGraph|
|    this driver do? / Who can use it?")           | |  - Taint Data-Flow Traces with Evidence Chains    |
|  - Jargon-free Problem List with technical toggle| |  - FNV-1a Instruction Fingerprint Patch Diffing   |
+------------------------+-------------------------+ +-------------------+-------------------------------+
                         |                                               |
                         +---------------------------+-------------------+
                                                     |
                                                     v
+---------------------------------------------------------------------------------------------------------+
| [STAGE 8] EXPORT ENGINE: STANDALONE HTML & JSON AUDIT REPORTS (analysis/report)                         |
|  - Standalone HTML Report (embedded dark/light responsive CSS, zero external scripts, HTML-escaped)    |
|  - Machine-readable dasa-report/1 JSON report for SIEM integration and automated security pipelines     |
+---------------------------------------------------------------------------------------------------------+
```

---

# Page 15: Progress Report – Zeroth Review

* **From Date:** First Week of July 2026
* **To Date:** Third Week of July 2026

### Activities Planned:
1. Literature review on Windows kernel exploitation primitives and Bring Your Own Vulnerable Driver (BYOVD) attack techniques.
2. Comparative study of existing binary analysis frameworks (IDA Pro, Ghidra headless, legacy Python DASA v1).
3. Identification of architectural gaps in static driver analysis, particularly concerning KMDF driver models and kernel taint tracking.
4. Formulation of problem statement, objectives, and selection of C++20 / Qt 6 toolchain.

### Completed / Pending:
* **Completed:** Studied WDM/KMDF driver architectures, Microsoft `wdffuncenum.h` function table specifications, and `CTL_CODE` encoding structures.
* **Completed:** Defined project scope, performance constraints, and selected dependencies (`LIEF`, `Capstone`, `mbedTLS`, `SQLite3`, `nlohmann/json`, `spdlog`).
* **Completed:** Setup initial development environment with CMake presets and `vcpkg` manifest configuration.
* **Pending:** Construction of synthetic driver test fixtures and disassembler integration.

---

# Page 16: Project Work – Zeroth Review Progress Report

### Summary of Progress:
The architectural foundation of **DASA v2** has been finalized. The limitations of legacy static driver analyzers—namely the inability to model KMDF object configurations (`WDF_IO_QUEUE_CONFIG`), lack of basic-block control flow graphs, absence of intra/inter-procedural taint propagation, and reliance on unverified string proximity—have been documented. The target modular architecture separating core static analysis (`dasa_core`), orchestration heuristics (`dasa_analysis`), visualization (`dasa_ui`), and application runtime (`dasa_app`) has been formulated.

### Zeroth Review - Status:
* **PPT Review:** Completed
* **Project Domain:** Acceptable (Cyber Security / Systems Security)
* **Project Title:** Acceptable (*Static Attack Surface Analysis and Taint Vulnerability Detection in Windows Kernel Drivers*)
* **Online Course:** Enrolled (Reverse Engineering / Windows Kernel Security)

### Review 1 - Expected Outcome:
Completion of the PE parsing module (`core/pe`), priority-seeded Capstone disassembly and function boundary discoverer (`core/functions`), and WDM/KMDF driver model handler recovery (`core/driver`).

---

# Page 17: Progress Report – Review I

* **From Date:** Fourth Week of July 2026
* **To Date:** First Week of September 2026

### Activities Planned:
1. Implementation of the PE parser using LIEF and mbedTLS for virtual memory mapping and Authenticode PKCS#7 verification.
2. Integration of the Capstone disassembler and implementation of recursive-descent function discovery seeded by `.pdata` and `AddressOfEntryPoint`.
3. Development of the intra-procedural value tracker to step past compiler `/GS` stubs (`GsDriverEntry`) and KMDF stubs (`FxDriverEntry`).
4. Recovery of WDM `DriverObject->MajorFunction[]` dispatches and KMDF `WDF_DRIVER_CONFIG` / `WDF_IO_QUEUE_CONFIG` callbacks.

### Completed / Pending:
* **Completed:** Virtual mapping of PE sections into `mappedImage` and extraction of entropy, checksums, and Authenticode signers.
* **Completed:** Recursive-descent function discoverer successfully identifying function boundaries and rejecting `0xCC` INT3 padding pointers.
* **Completed:** Implementation of the 458-entry KMDF DDI table (`WdfFunctionTable.cpp`) mapping `WdfFunctions_01xxx` indices to names.
* **Completed:** Automated recovery of `EvtDriverDeviceAdd`, `EvtIoDeviceControl`, and queue dispatch types.
* **Pending:** Anchored IOCTL comparison tracking and taint data-flow propagation.

---

# Page 18: Project Work – First Review Progress Report

### Summary of Progress:
Milestones for Phase 2, 3, and 4 have been achieved. The PE engine correctly parses x86 and x64 kernel binaries and validates Authenticode signatures. The recursive-descent function discoverer processes priority seeds and splits instruction streams into basic blocks while accurately resolving IAT calls. The driver model analyzer successfully steps through `GsDriverEntry` and `FxDriverEntryWorker` stubs, recovers all 28 WDM `IRP_MJ_*` dispatch slots, and extracts KMDF queue callbacks directly from stack-allocated configuration structures.

### First Review - Status:
* **Demo Shown:** YES (Command-line verification of PE extraction, function discovery, and driver model classification)
* **PPT Review:** Completed
* **Project Status:** Acceptable

### Review 2 - Expected Outcome:
Implementation of anchored IOCTL code extraction, device object/symlink resolution, kernel API risk cataloging, and the fixpoint taint data-flow analysis engine.

---

# Page 19: Progress Report – Review II

* **From Date:** Second Week of September 2026
* **To Date:** Third Week of October 2026

### Activities Planned:
1. Implementation of the anchored IOCTL extractor tracking `IoControlCode` through basic-block comparisons and cascading `sub` switches.
2. Tracking `RtlInitUnicodeString` into `IoCreateDevice(Secure)` and `IoCreateSymbolicLink` to pair device names with symbolic links and SDDL security descriptors.
3. Classification of 110+ kernel APIs and instruction-level scanning for privileged CPU intrinsics (`wrmsr`, `rdmsr`, `in`/`out`, `mov crN`).
4. Development of the intra/inter-procedural fixpoint taint data-flow engine to track `SystemBuffer` contents into sensitive sinks.

### Completed / Pending:
* **Completed:** Exact IOCTL extraction implemented, correctly ignoring buffer-length decoy comparisons.
* **Completed:** Device object recovery capturing `FILE_DEVICE_SECURE_OPEN` flags, exclusivity, and symbolic link targets.
* **Completed:** Call-graph reachability analysis mapping entry points to sensitive kernel API calls.
* **Completed:** Fixpoint taint analyzer propagating taint labels across basic blocks and direct calls while properly honoring `ProbeForRead` sanitization.
* **Pending:** Interactive graph visualization widgets and dual-mode UI construction.

---

# Page 20: Project Work – Second Review Progress Report

### Summary of Progress:
Core vulnerability detection capabilities (Phases 5, 6, 7, and 10) are fully functional. The IOCTL extractor distinguishes tracked comparisons from heuristic constants. The kernel security analyzer flags reachable critical APIs and privileged CPU instructions. The taint data-flow engine successfully traces tainted IRP inputs into `MmMapIoSpace`, `memcpy`, and `wrmsr` in synthetic test fixtures while verifying that probed pointers in `ProbedHelper` do not produce false alarms. 17 evidence-producing heuristic rules have been implemented to generate multi-step finding chains.

### Second Review - Status:
* **Demo Shown:** YES (Taint flow execution on `DASATaintSample.sys` and GoogleTest suite execution passing 100%)
* **PPT Review:** Completed
* **Project Status:** Acceptable

### Review 3 - Expected Outcome:
Finalization of the Qt 6 user interface (Simple Mode overview, interactive Sugiyama CFG and Call Graph views, patch diffing), SQLite persistence, and generation of self-contained audit reports.

---

# Page 21: Progress Report – Review III

* **From Date:** Fourth Week of October 2026
* **To Date:** Third Week of November 2026

### Activities Planned:
1. Implementation of the layered graph layout engine (Sugiyama method) for interactive CFG and Call Graph visualization.
2. Implementation of address-independent FNV-1a binary patch diffing (`analysis/diff`).
3. Development of Simple Mode widgets (traffic-light verdict, plain-English capability questions) and Expert Mode multi-dock window management.
4. Embedded SQLite database integration (`dasa.db`) for automatic analysis history, bookmarks, notes, and tagging.
5. Implementation of standalone, script-free HTML and JSON report generators.

### Completed / Pending:
* **Completed:** Interactive CFG and Call Graph widgets rendering color-coded branch edges, loop back-edges, and double-click navigation.
* **Completed:** Address-independent instruction fingerprinting successfully matching functions across binary builds.
* **Completed:** SQLite database persisting analyses with cascading foreign-key deletion and research tagging.
* **Completed:** Dual-mode Qt 6 interface fully integrated with dark theme styling.
* **Completed:** HTML/JSON report export verified on real Windows inbox drivers (`cng.sys`, `beep.sys`).
* **Pending:** Project closure documentation and final presentation preparation.

---

# Page 22: Project Work – Third Review Progress Report

### Summary of Progress:
The entire **DASA v2** platform is complete and validated. The application operates in both Simple Mode (for non-technical users) and Expert Mode (offering 25 specialized analysis docks). Experimental testing against synthetic fixtures and real-world system drivers demonstrates 100% test pass rates, rapid sub-second analysis times, accurate taint path tracking, and robust patch diffing. The documentation and report export features meet all project objectives.

### Third Review - Status:
* **Demo Shown:** YES (Complete GUI demonstration showing Simple Mode, Expert Mode, interactive CFGs, patch diffing, and HTML export)
* **PPT Review:** Completed
* **Project Status:** Acceptable
* **Final Documentation:** Submitted

---

# Page 23: Project Work – Closure Report

* **REPORT CONTENT VERIFIED:** YES
* **REPORT FORMATTING VERIFIED:** YES
* **CD / REPOSITORY COMPLETED AND SUBMITTED:** YES

### Verification Checklist:
* [x] **REPORT:** Final technical report in PDF and Word format.
* [x] **LITERATURE:** Reference papers and official technical documentation (WDF, PE/Authenticode, Capstone, BYOVD).
* [x] **SOURCE CODE:** Complete C++20 repository containing `core/`, `analysis/`, `ui/`, `app/`, `tests/`, `CMakeLists.txt`, `CMakePresets.json`, and `vcpkg.json`.
* [x] **PPT:** Presentation slide decks for Zeroth, First, Second, and Third Reviews.
* [x] **DEMO VIDEO / EXECUTABLE:** Compiled `dasa.exe` release binary and demonstration video recording.

---

# Page 24: Project to PO – PSO Mapping

| PO / PSO | Put Tick Mark | Remarks |
|:---:|:---:|:---|
| **PO1** | [x] | Applies mathematics, discrete logic, graph theory (DFS, Sugiyama layout, topological sort), and engineering fundamentals to complex binary reverse engineering. |
| **PO2** | [x] | Analyzes complex kernel security issues (BYOVD attacks, missing SDDLs, unprobed user pointers, arbitrary physical memory mapping) to reach substantiated technical conclusions. |
| **PO3** | [x] | Designs a robust multi-modular software architecture (`core`, `analysis`, `ui`, `app`) satisfying security, reliability, and human usability needs. |
| **PO4** | [x] | Conducts experimental investigations using synthetic and real Windows driver datasets, verifying results with automated GoogleTest test suites. |
| **PO5** | [x] | Leverages modern engineering and reverse engineering tools including Visual Studio 2022, CMake, Ninja, vcpkg, Capstone, LIEF, SQLite, and Qt 6. |
| **PO6** | [x] | Directly addresses societal security by providing system administrators with tools to identify vulnerable drivers used by ransomware and APT groups. |
| **PO7** | [x] | Evaluates software sustainability and execution efficiency by replacing heavy VMs with safe, non-executing static analysis. |
| **PO8** | [x] | Adheres strictly to defensive cybersecurity ethics by auditing signed binaries safely without executing untrusted code or distributing exploit payloads. |
| **PO9** | [x] | Demonstrates effective independent engineering practice, task planning, and project milestone execution. |
| **PO10** | [x] | Communicates complex reverse-engineering evidence through clear technical documentation, interactive graphical visualizations, and plain-language summaries. |
| **PO11** | [x] | Demonstrates sound engineering management principles through structured phase-based milestones, budget/resource allocation, and Gantt tracking. |
| **PO12** | [x] | Prepares for lifelong learning in the rapidly changing domain of operating system internals, kernel security mitigations, and binary analysis techniques. |
| **PSO1** | [x] | Develops viable, scalable solutions catering to real-world industrial cyber security challenges in Windows endpoint defense. |
| **PSO2** | [x] | Conducts focused cybersecurity research in automated static binary analysis, kernel taint tracking, and attack surface quantification. |

---

# Page 25: Notes

* **Platform Guarantee:** DASA v2 operates strictly in user mode and analyzes `.sys` files statically as data buffers. It never calls `ZwLoadDriver` or loads targets into kernel memory, ensuring 100% host stability during analysis.
* **Database Storage Location:** Analysis records and research annotations are persistently stored at `%LOCALAPPDATA%\DASA Project\DASA\dasa.db`.
* **Zero Script Externalities:** The exported HTML reports are completely self-contained with inline CSS and no external JavaScript or network dependencies, preventing data exfiltration during sensitive malware audits.
```