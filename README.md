# Physical Design Interview Placement Book: From Logic Gates to Signoff

**Author:** S. Eshwar Rao, Department of Electronic and Communication Engineering, Sarala Birla University

**Status:** Self-published first edition (2026), not peer reviewed.

## Summary

This is a 196-page study book for people preparing for physical design, static timing analysis and RTL interviews at semiconductor companies. It goes from logic gates and CMOS basics through Verilog, VHDL, Tcl, static timing analysis, the place-and-route flow and signoff. It includes about 458 numbered questions with worked answers, mock tests with answer keys, a formula sheet and a glossary.

## Read the book

[book/Physical_Design_Interview_Placement_Book.pdf](book/Physical_Design_Interview_Placement_Book.pdf)

To check that your copy is the original, compare its SHA-256 checksum with `CHECKSUM.sha256`:

```bash
sha256sum -c CHECKSUM.sha256
```

(On Windows PowerShell: `Get-FileHash book\Physical_Design_Interview_Placement_Book.pdf -Algorithm SHA256`)

Checksum of the current edition: `b76cbbf0cdf6227ccd1821ac8e4649c357a41e1064bd1866eeade7dbe6d8deea`

## What is in it

| Volume | Topic |
|---|---|
| 1 | Foundations: digital, CMOS and timing |
| 2 | Verilog and SystemVerilog for ASIC and PD |
| 3 | VHDL for interviews |
| 4 | Tcl and EDA scripting |
| 5 | Static timing analysis in depth |
| 6 | The physical design flow |
| 7 | Signoff, low power, DFT and ECO |
| 8 | Mock rounds and the hardest questions |
| 9-11, 14 | Company-style question banks |
| 12 | Basics deep dive |
| 13, 15 | Timed mock tests |
| Appendices | Formula sheet, glossary, topic index |

## Limitations and open questions

- This book is a study aid. Numerical examples are illustrative.
- Tool commands, option names and library behaviour differ between vendors and versions. Check the documentation of the tool you use.
- The company chapters paraphrase question themes that candidates have reported publicly on interview-review websites. Those reports are anonymous and unverified, and vary by team, role and year. They show what to practise, not what any company will ask.
- The book has not been peer reviewed. This repository does not include automated tests or reproduced results; none are claimed.
- It contains no company-confidential material.

## AI assistance

The book was drafted with the assistance of AI tools. The author directed the content and structure. Verify technical details against standards and vendor documentation before relying on them.

## Licence and permissions

Copyright (c) 2026 S. Eshwar Rao. All rights reserved. See [LICENSE](LICENSE). You may read it and keep one copy for personal study. Please do not re-upload, edit or redistribute it without written permission.

This work is not endorsed by any company named in it, by Sarala Birla University, or by any supervisor or research group.
