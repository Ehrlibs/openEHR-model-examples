Very simple example


## Presentation annotations (`ui.*`)

The OPT and `simple-diagnose-and-vitals.wt..json` carry `ui.*` path annotations (same scheme as
[`clinergy-thumb-pain`](../clinergy-thumb-pain/readme.md)): core = `ui.detail_priority` 0 (diagnosis name, respiration rate,
pulse rate, systolic and diastolic with `ui.inline_with_parent`=`simple`, temperature, SpO2); More = `ui.detail_priority` 1 with
`ui.disclosure`=`more` (blood pressure position, the inspired oxygen cluster with flow rate and on air). The Vital signs
section has `ui.organiser`=`yes` and the five event wrappers `ui.hide_structural`=`yes`.

Not reconciled: `simple-diagnose-and-vitals.t.json` (sem_ver 0.4.0, newer) differs from the OPT and web template (0.1.0
exports): EVALUATION and SECTION are 0..* in the `.t.json` but 0..1 in the OPT/web template, and the `.t.json` re-enables
problem_diagnosis at0009.1 and at0069.1 and body_temperature at0063.1. The OPT and web template need an Archetype Designer
re-export. The annotations are **not** in the `.t.json`, so a re-export will drop them until they are added there.
