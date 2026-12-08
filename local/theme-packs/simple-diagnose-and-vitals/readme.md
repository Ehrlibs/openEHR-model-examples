Very simple example


## Presentation annotations (`ui.*`)

The `.opt`, `.wt..json` and `.t.json` carry the same 20 `ui.*` annotations (same scheme as
[`clinergy-thumb-pain`](../clinergy-thumb-pain/readme.md)):

* Core, `ui.detail_priority` `0`: diagnosis name, respiration rate, pulse rate, systolic and diastolic (also
  `ui.inline_with_parent`=`simple`), temperature, SpO2.
* More, `ui.detail_priority` `1` and `ui.disclosure`=`more`: blood pressure position, the inspired oxygen cluster with flow rate
  and on air, and the optional clinical description and comments (see below).
* `ui.organiser`=`yes` on the Vital signs section; `ui.hide_structural`=`yes` on the five event wrappers.

Where they live:

* `.opt`: `<annotations path="...">` items (OPT 1.4), paths with `and name/value='Vital signs'` for the section.
* `.wt..json`: the node's `annotations` map.
* `.t.json`: on each template overlay, `annotations` (after `description`) =
  `{"@type": "RESOURCE_ANNOTATIONS", "documentation": {"en": {"<overlay-relative path>": {"<key>": "<value>"}}}}`, with paths
  written with the node ids of the overlay's own definition (for example `/data[at0001]/events[at0002.1]/data[at0003]/items[at0004.1]`)
  and `""` for the overlay's root. Only the original-language bag (`en`) is written, since the keys are language independent.
  The format follows Archetype Designer exports such as
  [`Care unit v2.t.json`](https://github.com/ErikSundvall/ehrtslib/blob/main/test_data/tjson/Care%20unit%20v2.t.json)
  (ehrtslib test data; overlay `annotations` with `documentation` → language → path → key → value) and the openEHR AOM2
  `RESOURCE_ANNOTATIONS` class. The annotations were added by script, not in Archetype Designer; re-importing the `.t.json` there
  is a good check.

## Reconciliation of `.t.json` (0.4.0) with `.opt` / `.wt..json` (were 0.1.0)

The `.t.json` is the newer, deliberately edited source (git history 40573df, 49774de, 3d11d53). Compared with the first export,
it changed four things that are now also in the OPT and web template:

1. SECTION (`vital_signs`) occurrences `0..1` to `0..*`.
2. EVALUATION (`problem_diagnosis`) occurrences `0..1` to `0..*`.
3. Optional elements re-enabled: problem_diagnosis `at0009` Clinical description and `at0069` Comment, body_temperature `at0063` Comment (each
   DV_TEXT, `0..1`, per the CKM archetypes). They are annotated as More.
4. `sem_ver` `0.4.0`, now in all three files.

Not mirrored: the redundant `1..1` occurrences the `.t.json` gained on some terminal nodes (`math_function/defining_code`, `value/type`),
which do not change the OPT. The `MD5-CAM-1.0.1` digests in the `.t.json` were not recomputed (they will be refreshed by the next Archetype Designer
export). Adding annotations did not change `sem_ver`; bumping it is the maintainer's call.
