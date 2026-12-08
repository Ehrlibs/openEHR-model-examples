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
* The only change to the OPT is the added `<annotations>` items listed below. The web template was regenerated from the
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
* Nodes without a Clinergy counterpart (for example the CKM archetypes' other elements) are left unannotated.

### Annotations (path = web template node id path below the root; the OPT path is that node's `aqlPath`)

| Node | Key | Value | Clinergy source / reason |
|---|---|---|---|
| `history` | `ui.organiser` | `yes` | Section History (symptom forms) |
| `examination` | `ui.organiser` | `yes` | Section Examination (ThumbExam) |
| `assessment` | `ui.organiser` | `yes` | Section Assessment (diagnosis forms) |
| `history/story_history` | `ui.hide_structural` | `yes` | RM wrapper, no Clinergy control |
| `history/story_history/any_event` | `ui.hide_structural` | `yes` | RM wrapper, no Clinergy control |
| `history/story_history/any_event/symptom_sign` | `ui.core_concept` | `yes` | ThumbPainSymptom / ThumbSwellingSymptom present-absent control (summaryType AbsentPresent) |
| `history/story_history/any_event/symptom_sign/anatomical_location` | `ui.hide_structural` | `yes` | Wrapper for laterality/sublocation rows |
| `history/story_history/any_event/symptom_sign/anatomical_location/laterality` | `ui.detail_priority` | `0` | firstLayer: laterality (pain, swelling) |
| `history/story_history/any_event/symptom_sign/anatomical_location/specific_site` | `ui.detail_priority` | `0` | firstLayer: sublocation (swelling) |
| `history/story_history/any_event/symptom_sign/episode_duration` | `ui.detail_priority` | `0` | firstLayer: QuantityDuration (pain, swelling) |
| `history/story_history/any_event/symptom_sign/character` | `ui.detail_priority` | `0` | firstLayer: AbsolutePainDescriptor (pain) |
| `history/story_history/any_event/symptom_sign/severity_category` | `ui.detail_priority` | `0` | firstLayer: AbsoluteSeverity (pain, swelling) |
| `history/story_history/any_event/symptom_sign/symptom_sign_frequency` | `ui.hide_structural` | `yes` | Wrapper for one frequency row |
| `history/story_history/any_event/symptom_sign/symptom_sign_frequency/frequency_category` | `ui.detail_priority` | `0` | firstLayer: AbsoluteFrequency (pain) |
| `history/story_history/any_event/symptom_sign/onset_timing` | `ui.detail_priority` | `0` | pain: moreLayer AbsoluteOnset; swelling: firstLayer AbsoluteOnset. Shared node, lowest LOD wins (OPEN QUESTION 1) |
| `history/story_history/any_event/symptom_sign/progression` | `ui.detail_priority` | `1` | moreLayer: AbsoluteProgress (pain, swelling) |
| `history/story_history/any_event/symptom_sign/progression` | `ui.disclosure` | `more` | moreLayer: AbsoluteProgress (pain, swelling) |
| `history/story_history/any_event/symptom_sign/pattern` | `ui.detail_priority` | `1` | moreLayer: AbsoluteProcessPattern (pain) |
| `history/story_history/any_event/symptom_sign/pattern` | `ui.disclosure` | `more` | moreLayer: AbsoluteProcessPattern (pain) |
| `history/story_history/any_event/symptom_sign/palpation_characteristics` | `ui.hide_structural` | `yes` | Wrapper for consistency/texture rows |
| `history/story_history/any_event/symptom_sign/palpation_characteristics/consistency` | `ui.detail_priority` | `1` | moreLayer: AbsoluteConsistency (swelling) |
| `history/story_history/any_event/symptom_sign/palpation_characteristics/consistency` | `ui.disclosure` | `more` | moreLayer: AbsoluteConsistency (swelling) |
| `history/story_history/any_event/symptom_sign/palpation_characteristics/surface_texture` | `ui.detail_priority` | `1` | moreLayer: AbsoluteTexture (swelling) |
| `history/story_history/any_event/symptom_sign/palpation_characteristics/surface_texture` | `ui.disclosure` | `more` | moreLayer: AbsoluteTexture (swelling) |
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

## Limitations and open questions

1. **Shared nodes.** Pain and swelling share one `symptom_sign` archetype node, so one path can carry only one value.
   Onset is More in pain but first layer in swelling; the lowest level (0) wins.
2. **Nested use of one archetype.** Swelling's criterial links (pain, tenderness, erythema) are further `symptom_sign` instances and cannot be annotated separately with plain archetype paths.
3. **Flag token.** `true` would be the natural value, but ehrtslib 0.20.0's OPT XML parser turns an item text `true` into a boolean and silently drops it, so `yes` is used.
4. **Values and numbering.** `more` versus PEN&PAD's Additional / More / Further, and the `2*depth+layer` numbering, are my choices.
5. **Inheritance and defaults.** It is undefined what an unannotated optional node means, and whether children inherit a parent's `ui.disclosure`.
6. **Template id.** `v2.opt` is the *uncoded* variant (`DV_TEXT` where the coded `thumb-pain.opt` has `DV_CODED_TEXT`); the workbench's registered template is the coded one.
7. **Source headers.** Some `data/forms/*.yaml` headers in the workbench still read "Private study copy: do not redistribute or publish", while `data/README.md` records the owner's approval; the owner should confirm before this is merged.
