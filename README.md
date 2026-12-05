# Compliance Translation Matrix: Supplementary Materials

Supplementary materials for the BICT Honours mini-dissertation:

> Phutiyagae, T. (2026). *Mapping Prudential Authority Requirements to AWS Security Controls: A Compliance Translation Matrix for South African Financial Institutions* [Honours mini-dissertation]. University of Mpumalanga, School of Computing and Mathematical Sciences. Supervisor: Dr H. Mauwa.

The dissertation refers to these files in its appendix on online supplementary materials. **Release v1.0 is the version submitted for examination on 17 December 2026.** Any later change will appear as a new release; v1.0 will not be altered.

## Contents

| File | What it is |
|---|---|
| **S1** `S1_CTM_Matrix.pdf` | The Compliance Translation Matrix: all 213 coded regulatory expectations, with the legal force and scope of each source instrument, the mapped AWS Security Pillar practices, the classification and its reasoning, and the POPIA section 19 and National Policy on Data and Cloud overlays. A reading key is on the first page. |
| `S1_CTM_Matrix.xlsx`, `S1_CTM_Matrix.csv` | The same matrix as a spreadsheet and as CSV (UTF-8), with the overlay reasoning and correspondences between instruments. Values only. |
| **S2** `S2_CTM_Codebook_v1.1.1.pdf` (and `.docx`) | The codebook that governed the coding (version 1.1.1), with its revision history. |
| **S3** `S3_CTM_Decision_Log.xlsx` | The decision log and audit trail: coded units, every coding and classification decision with its reasoning, the screening register, codebook revisions, the second-pass drift register, the register of supplementary AWS documents, the Security Pillar control reference and summary counts. The README sheet inside the workbook explains each sheet. |
| **S4** `S4_AWS_Document_Register.pdf` (and `.csv`) | Every AWS document consulted beyond the Security Pillar, with its URL, date and time of access and the units it informed. |

## Reading the matrix

- **Classifications** record the capability of documented, customer-configurable AWS Security Pillar practices. They do not assert that any institution's configuration meets an expectation.
  - **A**: addressed in full.
  - **P**: partially addressed; the residual element rests with the institution.
  - **N**: not addressed after a logged search.
  - **O**: outside the configurable surface (organisational, contractual or procedural).
- **Legal force follows the source instrument:**
  - Joint Communication 2 of 2025, s. 4, is headed "Recommended best practice" and is not binding.
  - Directive 3 of 2018 is binding on banks.
  - Guidance Note 5 of 2018 is guidance that carries weight through the Directive.
- **POPIA section 19 overlay:** every "Yes" is conditional on the data concerned including personal information.
- **National Policy on Data and Cloud overlay:** a data-sovereignty signal only. It imposes no residency obligation on private financial institutions.

## What is not included

The source documents are not reproduced here because of copyright:

- the regulatory instruments;
- the AWS Well-Architected Framework documents;
- the saved copies of AWS web pages.

Full references are given in the dissertation's reference list. Each AWS page can be retrieved from the URL in S4.

## Author

Tumiso Phutiyagae, BICT Honours, University of Mpumalanga, 2026.
