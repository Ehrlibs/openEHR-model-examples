# Clinergy thumb-pain encounter, annotated theme pack

An openEHR operational template (OPT 1.4) and web template for a small thumb-pain encounter
(history with symptom forms, assessment, examination), annotated with presentation hints (`ui.*`) that
describe which parts of the form are **core** and which are **More** (progressive disclosure).
It is a second worked example next to [`simple-diagnose-and-vitals`](../simple-diagnose-and-vitals/),
and it also exercises nesting: symptom form, then linked diagnosis and examination forms, then a sub-examination.

## Provenance

* The layering (first layer = core, `>>` layer = More, linked and nested forms) comes from the PEN&PAD / Clinergy
  thumb pain and thumb swelling forms (1997-8), as extracted in
  [clinergy-extractor](https://github.com/erik-sundvalls-bots/clinergy-extractor) and used in
  [penpad-clinergy-workbench](https://github.com/erik-sundvalls-bots/penpad-clinergy-workbench)
  (`data/ThumbPainSymptom.yaml`, `data/ThumbSwellingSymptom.yaml`, `data/forms/*`).
* The template is `templates/thumb-pain-encounter.v2.opt` from the workbench at commit
  [`de32f8b`](https://github.com/erik-sundvalls-bots/penpad-clinergy-workbench/commit/de32f8b7374d9f291538cb1fccc53e31b92f8e66).
  Public walkthrough: <https://pen-pad-revival.github.io/docs/clinergy-thumb-pain-demo/>.
* Changes to the workbench OPT: the added `<annotations>` items listed below, and one structural change: the single
  `CLUSTER.symptom_sign.v2` node of the History story is split into two name-constrained sibling instances, `Thumb pain` and
  `Thumb swelling` (with their `L10n.en`/`L10n.sv` names), so that each Clinergy symptom form gets its own template path
  (see *Pain and swelling as separate instances*). The workbench composer still writes one unnamed `Symptom/Sign` cluster
  and would need to name its clusters `Thumb pain` / `Thumb swelling` to match. The web template was regenerated from the
  annotated OPT with ehrtslib 0.20.0 (`buildWebTemplate`, the same generator as the workbench) and differs from an
  un-annotated regeneration only in the `annotations` maps.
* The archetypes inside the template come from openEHR CKM and keep their own licences and SNOMED CT bindings.

## Copyright

Clinergy content is © 1997-8 Semantic Technologies Ltd / Victoria University of Manchester; small extract published with the owner's approval for demonstration

This pack is not a release of Clinergy as open source and no licence to Clinergy beyond that demonstration approval is
implied. No original 1998 images or screenshots are included. No OpenGALEN names are included in the OPT or web template
(the workbench's own mapping files do contain some; those fall under the
[GALEN Open Source License](https://opengalen.eggbird.eu/gosl.html)).

## Files

| File | Content |
|---|---|
| `clinergy-thumb-pain.opt` | OPT 1.4, template id `thumb-pain-encounter.v2-uncoded`, with `ui.*` path annotations |
| `clinergy-thumb-pain.wt.json` | Web template generated from the OPT; every annotated node carries its `ui.*` keys in `annotations` |

## Annotation scheme

The key names are those of the presentation-annotation vocabulary in the *openEHR UI annotations* draft
(`ui.detail_priority`, `ui.disclosure`, `ui.organiser`, `ui.core_concept`, `ui.hide_structural`). That draft names the keys
but leaves value formats to implementation policy, so the values below are **a proposal**, see open questions.

* `ui.detail_priority` is an integer string, the level of detail: `2 * depth + layer`, where depth is 0 for the symptom
  form, 1 for linked diagnosis and examination forms, 2 for a sub-examination, and layer is 0 for the first Clinergy layer
  and 1 for the `>>` (More) layer. `0` is always shown; higher values are revealed progressively.
* `ui.disclosure` is `more` on everything with a level above 0 (PEN&PAD "More").
* `ui.organiser`, `ui.core_concept`, `ui.hide_structural` are flags with the value `yes`.
* Every annotated node is explicit; no inheritance from parent nodes is assumed.
* Nodes without a Clinergy counterpart (for example the CKM archetypes' other elements, or swelling-only nodes in the pain instance) are left unannotated.

### Annotations (path = web template node id path below the root; the OPT path is that node's `aqlPath`)

| Node | Key | Value | Clinergy source / reason |
|---|---|---|---|
| `history` | `ui.organiser` | `yes` | Section History (symptom forms) |
| `examination` | `ui.organiser` | `yes` | Section Examination (ThumbExam) |
| `assessment` | `ui.organiser` | `yes` | Section Assessment (diagnosis forms) |
| `history/story_history` | `ui.hide_structural` | `yes` | RM wrapper, no Clinergy control |
| `history/story_history/any_event` | `ui.hide_structural` | `yes` | RM wrapper, no Clinergy control |
| `history/story_history/any_event/thumb_pain` | `ui.core_concept` | `yes` | ThumbPainSymptom present-absent control (summaryType AbsentPresent) |
| `history/story_history/any_event/thumb_pain/anatomical_location` | `ui.hide_structural` | `yes` | Wrapper for the laterality row |
| `history/story_history/any_event/thumb_pain/anatomical_location/laterality` | `ui.detail_priority` | `0` | ThumbPainSymptom firstLayer: laterality |
| `history/story_history/any_event/thumb_pain/episode_duration` | `ui.detail_priority` | `0` | ThumbPainSymptom firstLayer: QuantityDuration |
| `history/story_history/any_event/thumb_pain/character` | `ui.detail_priority` | `0` | ThumbPainSymptom firstLayer: AbsolutePainDescriptor |
| `history/story_history/any_event/thumb_pain/severity_category` | `ui.detail_priority` | `0` | ThumbPainSymptom firstLayer: AbsoluteSeverity |
| `history/story_history/any_event/thumb_pain/symptom_sign_frequency` | `ui.hide_structural` | `yes` | Wrapper for one frequency row |
| `history/story_history/any_event/thumb_pain/symptom_sign_frequency/frequency_category` | `ui.detail_priority` | `0` | ThumbPainSymptom firstLayer: AbsoluteFrequency |
| `history/story_history/any_event/thumb_pain/onset_timing` | `ui.detail_priority` | `1` | ThumbPainSymptom moreLayer: AbsoluteOnset |
| `history/story_history/any_event/thumb_pain/onset_timing` | `ui.disclosure` | `more` | ThumbPainSymptom moreLayer: AbsoluteOnset |
| `history/story_history/any_event/thumb_pain/progression` | `ui.detail_priority` | `1` | ThumbPainSymptom moreLayer: AbsoluteProgress |
| `history/story_history/any_event/thumb_pain/progression` | `ui.disclosure` | `more` | ThumbPainSymptom moreLayer: AbsoluteProgress |
| `history/story_history/any_event/thumb_pain/pattern` | `ui.detail_priority` | `1` | ThumbPainSymptom moreLayer: AbsoluteProcessPattern |
| `history/story_history/any_event/thumb_pain/pattern` | `ui.disclosure` | `more` | ThumbPainSymptom moreLayer: AbsoluteProcessPattern |
| `history/story_history/any_event/thumb_swelling` | `ui.core_concept` | `yes` | ThumbSwellingSymptom present-absent control (summaryType AbsentPresent) |
| `history/story_history/any_event/thumb_swelling/anatomical_location` | `ui.hide_structural` | `yes` | Wrapper for laterality/sublocation rows |
| `history/story_history/any_event/thumb_swelling/anatomical_location/laterality` | `ui.detail_priority` | `0` | ThumbSwellingSymptom firstLayer: laterality |
| `history/story_history/any_event/thumb_swelling/anatomical_location/specific_site` | `ui.detail_priority` | `0` | ThumbSwellingSymptom firstLayer: sublocation |
| `history/story_history/any_event/thumb_swelling/episode_duration` | `ui.detail_priority` | `0` | ThumbSwellingSymptom firstLayer: QuantityDuration |
| `history/story_history/any_event/thumb_swelling/severity_category` | `ui.detail_priority` | `0` | ThumbSwellingSymptom firstLayer: AbsoluteSeverity |
| `history/story_history/any_event/thumb_swelling/onset_timing` | `ui.detail_priority` | `0` | ThumbSwellingSymptom firstLayer: AbsoluteOnset (More in thumb pain, hence the separate instance) |
| `history/story_history/any_event/thumb_swelling/progression` | `ui.detail_priority` | `1` | ThumbSwellingSymptom moreLayer: AbsoluteProgress |
| `history/story_history/any_event/thumb_swelling/progression` | `ui.disclosure` | `more` | ThumbSwellingSymptom moreLayer: AbsoluteProgress |
| `history/story_history/any_event/thumb_swelling/palpation_characteristics` | `ui.hide_structural` | `yes` | Wrapper for consistency/texture rows |
| `history/story_history/any_event/thumb_swelling/palpation_characteristics/consistency` | `ui.detail_priority` | `1` | ThumbSwellingSymptom moreLayer: AbsoluteConsistency |
| `history/story_history/any_event/thumb_swelling/palpation_characteristics/consistency` | `ui.disclosure` | `more` | ThumbSwellingSymptom moreLayer: AbsoluteConsistency |
| `history/story_history/any_event/thumb_swelling/palpation_characteristics/surface_texture` | `ui.detail_priority` | `1` | ThumbSwellingSymptom moreLayer: AbsoluteTexture |
| `history/story_history/any_event/thumb_swelling/palpation_characteristics/surface_texture` | `ui.disclosure` | `more` | ThumbSwellingSymptom moreLayer: AbsoluteTexture |
| `assessment/problem_diagnosis` | `ui.core_concept` | `yes` | Diagnosis present/possible/excluded control (summaryType PresentPossibleExcluded) |
| `assessment/problem_diagnosis/anatomical_location` | `ui.hide_structural` | `yes` | Wrapper for laterality row |
| `assessment/problem_diagnosis/anatomical_location/laterality` | `ui.detail_priority` | `2` | ThumbSprain/ThumbFracture/ThumbJointDislocation firstLayer: laterality |
| `assessment/problem_diagnosis/anatomical_location/laterality` | `ui.disclosure` | `more` | ThumbSprain/ThumbFracture/ThumbJointDislocation firstLayer: laterality |
| `assessment/problem_diagnosis/date_time_of_onset` | `ui.detail_priority` | `2` | firstLayer: QuantityDuration / QuantityTimeOcc |
| `assessment/problem_diagnosis/date_time_of_onset` | `ui.disclosure` | `more` | firstLayer: QuantityDuration / QuantityTimeOcc |
| `assessment/problem_diagnosis/severity` | `ui.detail_priority` | `2` | firstLayer: AbsoluteSeverity |
| `assessment/problem_diagnosis/severity` | `ui.disclosure` | `more` | firstLayer: AbsoluteSeverity |
| `assessment/problem_diagnosis/problem_qualifier` | `ui.hide_structural` | `yes` | Wrapper for progression/healing rows |
| `assessment/problem_diagnosis/problem_qualifier/progression` | `ui.detail_priority` | `2` | firstLayer: AbsoluteProgress (sprain, dislocation) |
| `assessment/problem_diagnosis/problem_qualifier/progression` | `ui.disclosure` | `more` | firstLayer: AbsoluteProgress (sprain, dislocation) |
| `assessment/problem_diagnosis/problem_qualifier/resolution_phase` | `ui.detail_priority` | `2` | firstLayer: AbsoluteHealingCharacter (fracture) |
| `assessment/problem_diagnosis/problem_qualifier/resolution_phase` | `ui.disclosure` | `more` | firstLayer: AbsoluteHealingCharacter (fracture) |
| `examination/physical_examination_findings` | `ui.hide_structural` | `yes` | RM wrapper, no Clinergy control |
| `examination/physical_examination_findings/any_event` | `ui.hide_structural` | `yes` | RM wrapper, no Clinergy control |
| `examination/physical_examination_findings/any_event/physical_examination_findings` | `ui.organiser` | `yes` | ThumbExam (per side), groups its signs and the sub-exam |
| `examination/physical_examination_findings/any_event/physical_examination_findings/anatomical_location` | `ui.hide_structural` | `yes` | Wrapper for the side of the exam |
| `examination/physical_examination_findings/any_event/physical_examination_findings/anatomical_location/laterality` | `ui.detail_priority` | `2` | ThumbExam perSide [left, right] |
| `examination/physical_examination_findings/any_event/physical_examination_findings/anatomical_location/laterality` | `ui.disclosure` | `more` | ThumbExam perSide [left, right] |
| `examination/physical_examination_findings/any_event/physical_examination_findings/tenderness` | `ui.core_concept` | `yes` | ThumbExam signs0: TendernessSign present-absent control |
| `examination/physical_examination_findings/any_event/physical_examination_findings/tenderness` | `ui.detail_priority` | `2` | ThumbExam signs0: TendernessSign present-absent control |
| `examination/physical_examination_findings/any_event/physical_examination_findings/tenderness` | `ui.disclosure` | `more` | ThumbExam signs0: TendernessSign present-absent control |
| `examination/physical_examination_findings/any_event/physical_examination_findings/range_of_motion_of_a_joint` | `ui.organiser` | `yes` | ThumbMovementExam sub-exam (level 2) with one movement per instance |
| `examination/physical_examination_findings/any_event/physical_examination_findings/range_of_motion_of_a_joint` | `ui.detail_priority` | `4` | ThumbMovementExam sub-exam (level 2) with one movement per instance |
| `examination/physical_examination_findings/any_event/physical_examination_findings/range_of_motion_of_a_joint` | `ui.disclosure` | `more` | ThumbMovementExam sub-exam (level 2) with one movement per instance |
| `examination/physical_examination_findings/any_event/physical_examination_findings/range_of_motion_of_a_joint/qualitative_range` | `ui.detail_priority` | `4` | ThumbMovementSign firstLayer: RelativeRangeJointArticulation |
| `examination/physical_examination_findings/any_event/physical_examination_findings/range_of_motion_of_a_joint/qualitative_range` | `ui.disclosure` | `more` | ThumbMovementSign firstLayer: RelativeRangeJointArticulation |
| `examination/physical_examination_findings/any_event/physical_examination_findings/range_of_motion_of_a_joint/pain_on_movement` | `ui.detail_priority` | `4` | ThumbMovementSign firstLayer: criterialLink ConseqPainOnMovement |
| `examination/physical_examination_findings/any_event/physical_examination_findings/range_of_motion_of_a_joint/pain_on_movement` | `ui.disclosure` | `more` | ThumbMovementSign firstLayer: criterialLink ConseqPainOnMovement |

## Pain and swelling as separate instances

ThumbPainSymptom and ThumbSwellingSymptom share the same archetype, `openEHR-EHR-CLUSTER.symptom_sign.v2`, but Clinergy
gives them different layers: AbsoluteOnset is More for pain and first layer for swelling. With one constraint node, both
forms would share one path and one annotation. The pack therefore has two sibling constraint nodes with a name constraint
(plain ADL 1.4 / OPT 1.4, `name/value`):

| Form | Web template id | Path ending |
|---|---|---|
| Thumb pain | `thumb_pain` | `.../items[openEHR-EHR-CLUSTER.symptom_sign.v2 and name/value='Thumb pain']/items[at0164]` (`ui.detail_priority` 1) |
| Thumb swelling | `thumb_swelling` | `.../items[openEHR-EHR-CLUSTER.symptom_sign.v2 and name/value='Thumb swelling']/items[at0164]` (`ui.detail_priority` 0) |

Both instances keep the full archetype content (the OPT is larger for it); only the nodes with a Clinergy counterpart
are annotated, the rest is left unannotated.

**Future option, not implemented: ADL2 overlays.** In ADL2, a template can carry several template overlays that specialise
the same base archetype (for example `openEHR-EHR-CLUSTER.ovl-symptom_sign-001.v2` for pain and `...-002.v2` for swelling,
both with parent `symptom_sign.v2`, as `simple-diagnose-and-vitals.t.json` does for its archetypes). Each overlay then has its
own overlay-relative annotations and can exclude nodes that do not apply, with no name constraint needed. That needs
Archetype Designer / `.t.json` tooling and an ADL2-aware flattener. This pack ships no `.t.json`: it is authored as OPT 1.4, so
there is nothing to keep in sync.

## Limitations and open questions

1. **Criterial links.** Swelling's criterial links (pain, tenderness, erythema) are more `symptom_sign` instances. They could be
   split the same way (further name-constrained siblings) but are not modelled here.
2. **Flag token.** `true` would be the natural value, but ehrtslib 0.20.0's OPT XML parser turns an item text `true` into a boolean and silently drops it, so `yes` is used (an ehrtslib issue is being filed separately).
3. **Values and numbering.** `more` versus PEN&PAD's Additional / More / Further, and the `2*depth+layer` numbering, are my choices.
4. **Inheritance and defaults.** It is undefined what an unannotated optional node means, and whether children inherit a parent's `ui.disclosure`.
5. **Template id.** `v2.opt` is the *uncoded* variant (`DV_TEXT` where the coded `thumb-pain.opt` has `DV_CODED_TEXT`); the workbench's registered template is the coded one.
