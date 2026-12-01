# Change review

**TL;DR:** 4 source(s) need review, 1 billing code(s) on the changed lines.

[Back to the dashboard](https://mp321.github.io/RevInt-SourceWatch/) - script last ran 2026-12-01.

Each block below is one flagged source: what happened, any billing codes found on the changed lines (heuristic - **verify each against the linked source before acting**), and a link to the official document.

<div style="height:1.6em"></div>

## fpact_news_archive - Family PACT

<div style="height:3px;background:#1f4e79;border-radius:2px;margin:.15em 0 1.2em"></div>

<span style="display:inline-block;padding:.1em .6em;border-radius:1em;font-size:.82em;font-weight:600;background:#ffebe9;color:#7a271a;white-space:nowrap">Needs review</span> `LINKS_CHANGED` - detected 2026-12-01

**What happened:** The list of files this page links to changed: +1 added, -1 removed. The page's own wording did not have to change for this to flag.

- added: [https://familypact.org/client-eligibility-certification-cec-form-and-family-pact-portal-updates/](https://familypact.org/client-eligibility-certification-cec-form-and-family-pact-portal-updates/)
- removed: [https://familypact.org/planned-family-pact-portal-production-outage-april-3-5-2026/](https://familypact.org/planned-family-pact-portal-production-outage-april-3-5-2026/)

**Source of truth:** [https://familypact.org/news-and-updates-archive/](https://familypact.org/news-and-updates-archive/)

**Follow-up:** triage per announcement

<div style="height:1.6em"></div>

## fqhc_cms_center - FQHC

<div style="height:3px;background:#1f4e79;border-radius:2px;margin:.15em 0 1.2em"></div>

<span style="display:inline-block;padding:.1em .6em;border-radius:1em;font-size:.82em;font-weight:600;background:#ffebe9;color:#7a271a;white-space:nowrap">Needs review</span> `CHANGED` - detected 2026-12-01

**What happened:** The text of this document is not the same as the copy stored at the last check.

**Source of truth:** [https://www.cms.gov/medicare/payment/prospective-payment-systems/federally-qualified-health-centers-fqhc-center](https://www.cms.gov/medicare/payment/prospective-payment-systems/federally-qualified-health-centers-fqhc-center)

**Codes on the changed lines** (machine-extracted, verify each):

| Code | System | What | Confidence | Open at |
|---|---|---|---|---|
| `10501` | CPT | both | medium | [source](https://www.cms.gov/medicare/payment/prospective-payment-systems/federally-qualified-health-centers-fqhc-center) |

**Full before/after diff:** [reports/diffs/20261201T042443Z_fqhc--fqhc_cms_center.md](https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261201T042443Z_fqhc--fqhc_cms_center.md)

<div style="height:1.6em"></div>

## mcp_apl_index - Managed Medi-Cal

<div style="height:3px;background:#1f4e79;border-radius:2px;margin:.15em 0 1.2em"></div>

<span style="display:inline-block;padding:.1em .6em;border-radius:1em;font-size:.82em;font-weight:600;background:#ffebe9;color:#7a271a;white-space:nowrap">Needs review</span> `CHANGED` - detected 2026-12-01

**What happened:** The text of this document is not the same as the copy stored at the last check.

**Source of truth:** [https://www.dhcs.ca.gov/formsandpubs/Pages/AllPlanLetters.aspx](https://www.dhcs.ca.gov/formsandpubs/Pages/AllPlanLetters.aspx)

**Full before/after diff:** [reports/diffs/20261201T042438Z_managed_medi_cal--mcp_apl_index.md](https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261201T042438Z_managed_medi_cal--mcp_apl_index.md)

<div style="height:1.6em"></div>

## ncci_medicaid_files - NCCI

<div style="height:3px;background:#1f4e79;border-radius:2px;margin:.15em 0 1.2em"></div>

<span style="display:inline-block;padding:.1em .6em;border-radius:1em;font-size:.82em;font-weight:600;background:#ffebe9;color:#7a271a;white-space:nowrap">Needs review</span> `CHANGED` - detected 2026-12-01

**What happened:** The text of this document is not the same as the copy stored at the last check.

**Source of truth:** [https://www.cms.gov/medicare/coding-billing/ncci-medicaid/medicaid-ncci-edit-files](https://www.cms.gov/medicare/coding-billing/ncci-medicaid/medicaid-ncci-edit-files)

**Full before/after diff:** [reports/diffs/20261201T042507Z_ncci--ncci_medicaid_files.md](https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261201T042507Z_ncci--ncci_medicaid_files.md)

<div style="height:1.6em"></div>

## Change history

<div style="height:3px;background:#1f4e79;border-radius:2px;margin:.15em 0 1.2em"></div>

<details style="margin:.3em 0 1.1em 0">
<summary>Last 20 recorded change event(s) (newest first)</summary>
<table style="font-size:.9em;line-height:1.5">
<tr><th>Date</th><th>Source</th><th>Status</th><th>Diff</th></tr>
<tr><td>2026-12-01</td><td><code>ncci_medicaid_files</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261201T042507Z_ncci--ncci_medicaid_files.md">diff</a></td></tr>
<tr><td>2026-12-01</td><td><code>fqhc_cms_center</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261201T042443Z_fqhc--fqhc_cms_center.md">diff</a></td></tr>
<tr><td>2026-12-01</td><td><code>mcp_apl_index</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261201T042438Z_managed_medi_cal--mcp_apl_index.md">diff</a></td></tr>
<tr><td>2026-12-01</td><td><code>fpact_news_archive</code></td><td><code>LINKS_CHANGED</code></td><td></td></tr>
<tr><td>2026-11-24</td><td><code>ncci_medicaid_files</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261124T012858Z_ncci--ncci_medicaid_files.md">diff</a></td></tr>
<tr><td>2026-11-24</td><td><code>fqhc_cms_center</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261124T012833Z_fqhc--fqhc_cms_center.md">diff</a></td></tr>
<tr><td>2026-11-24</td><td><code>mcp_apl_index</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261124T012829Z_managed_medi_cal--mcp_apl_index.md">diff</a></td></tr>
<tr><td>2026-11-16</td><td><code>rev_general_medicine_manuals</code></td><td><code>REVISION_NOTICE</code></td><td></td></tr>
<tr><td>2026-11-16</td><td><code>rev_obstetrics_manuals</code></td><td><code>REVISION_NOTICE</code></td><td></td></tr>
<tr><td>2026-11-16</td><td><code>rev_clinics_hospitals_manuals</code></td><td><code>REVISION_NOTICE</code></td><td></td></tr>
<tr><td>2026-11-16</td><td><code>rev_inpatient_manuals</code></td><td><code>REVISION_NOTICE</code></td><td></td></tr>
<tr><td>2026-11-16</td><td><code>fqhc_cms_center</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261116T231125Z_fqhc--fqhc_cms_center.md">diff</a></td></tr>
<tr><td>2026-11-16</td><td><code>mcp_apl_index</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261116T231120Z_managed_medi_cal--mcp_apl_index.md">diff</a></td></tr>
<tr><td>2026-11-09</td><td><code>ncci_medicaid_files</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261109T231643Z_ncci--ncci_medicaid_files.md">diff</a></td></tr>
<tr><td>2026-11-09</td><td><code>fqhc_cms_center</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261109T231619Z_fqhc--fqhc_cms_center.md">diff</a></td></tr>
<tr><td>2026-11-09</td><td><code>mcp_apl_index</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261109T231615Z_managed_medi_cal--mcp_apl_index.md">diff</a></td></tr>
<tr><td>2026-11-09</td><td><code>fpact_news_archive</code></td><td><code>LINKS_CHANGED</code></td><td></td></tr>
<tr><td>2026-11-02</td><td><code>fqhc_cms_center</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261102T223516Z_fqhc--fqhc_cms_center.md">diff</a></td></tr>
<tr><td>2026-10-26</td><td><code>ncci_medicaid_files</code></td><td><code>CHANGED</code></td><td><a href="https://github.com/mp321/RevInt-SourceWatch/blob/main/reports/diffs/20261026T194329Z_ncci--ncci_medicaid_files.md">diff</a></td></tr>
<tr><td>2026-10-26</td><td><code>rev_general_medicine_manuals</code></td><td><code>REVISION_NOTICE</code></td><td></td></tr>
</table>
</details>

---

Machine-generated review aid, rebuilt each time script is ran. Do not consider an official source of record - validate any item against the live official source before acting. Provided as-is, without warranty. Built and maintained by [Michael Phipps](https://github.com/mp321); released under the MIT license ([LICENSE](https://github.com/mp321/RevInt-SourceWatch/blob/main/LICENSE)), credit appreciated if you reuse it.
