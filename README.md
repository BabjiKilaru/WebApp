# Gait Laboratory Application Modernization
## Comparison Dates – Findings, Proposed Changes and Clinical Feedback

**Prepared by:** Babji Kilaru

### 1. Overview

As part of the development of the new Gait Laboratory application, I reviewed the existing **Set Comparison Dates** functionality to understand how historical visits and testing conditions are selected, how these selections influence clinical reports, and how this functionality can be improved in the new application.

The purpose of this document is to share my understanding of the existing functionality, clarify certain observations, and gather feedback from the clinical team before implementing the comparison and reporting features.

### 2. Understanding the Existing Functionality

The Set Comparison Dates page displays the current visit alongside the patient's previous attended visits. It provides 18 comparison options, which remain the same regardless of whether the current visit is Gait, Running, Upper Extremity or Movement Disorder.

My understanding of the existing functionality is as follows:

- **Any:** Establishes the general comparison dates used when no specific comparison has been selected for an assessment.
- **Individual test selections:** Allow different historical dates to be selected for individual assessments instead of using the general comparison dates.
- **Condition selections:** Allow comparisons between specific testing conditions within the same visit or across different visits, such as barefoot, footwear or assistive device conditions.
- **Gray boxes:** Indicate that some data is available for the corresponding assessment or testing condition.

By default, the application selects up to two of the most recent eligible previous visits when no comparison settings have been established.

An important observation is that leaving an individual assessment unchecked does not necessarily mean that historical data will be excluded. The assessment may still use the dates selected under **Any**.

### 3. Comparison Options and Their Impact on Reports

The following table lists the comparison options in the same order as they appear in the existing application and describes their identified impact on clinical reports.

| Comparison Option | Identified Report Impact |
|---|---|
| Any | General comparison dates, CPCHILD, hip scores and assessments without individual selections. |
| Gait_PTExam | Compendium, Interpretation and PT Evaluation reports, including PROM, motor control, tone, pain and functional assessments. |
| Running_ PTExam | Running Compendium and PT Evaluation comparison reports. |
| UpperExtremity_Physical Exam | Compendium, Interpretation and PT Evaluation reports, including PROM, tone and SHUEE. |
| Gait_Kinematics | Temporal/Spatial and Kinematics sections of the Interpretation Report. |
| UpperExtremity_Kinematics | Upper Extremity Kinematics section of the Interpretation Report. |
| Running_Kinematics | Separate option exists, but the running report appears to use Gait_Kinematics selections. |
| Gait_MultisegmentFoot Kinematics | Foot Model section of the Interpretation Report. |
| Gait_Kinetics | Kinetics section of the Interpretation Report. |
| Running_Kinetics | Separate option exists, but the running report appears to use Gait_Kinetics selections. |
| Gait_FootPressure | Pedobarograph section of the Interpretation Report. |
| Gait_Metabolic_Walking Only | Separate selection exists; no independent report comparison was identified. |
| Gait_Metabolic_Exercise | Separate selection exists; no independent report comparison was identified. |
| Gait_Metabolic_Walking and Exercise | Metabolic Assessment section of the Interpretation Report. |
| PODSI_parent reported | Parent-reported questionnaire score comparisons in the Compendium and Interpretation reports. |
| PODSI _adolescent reported | Adolescent-reported questionnaire score comparisons in the Compendium and Interpretation reports. |
| Gait_Pictures | Historical photograph comparisons in the Compendium Report. |
| Gait_StepWatch | Separate selection exists, but its direct impact on historical report comparisons could not be identified. |

The comparison selections determine which historical clinical data is presented in the reports. They do not modify the original examination findings or patient records.

Additionally, changing comparison dates does not appear to automatically regenerate the existing graphical images in the Compendium Report. Previously generated and finalized PDFs also remain unchanged.

### 4. Observations and Clarifications Required

During my review, I identified several areas where I would appreciate clarification from the clinical team.

**Display of Comparison Options**

The existing application displays all 18 options regardless of the selected visit type or whether data is available.

- Is it necessary to display all 18 options for every visit?
- Would displaying only relevant assessments based on the visit type and available data be more useful?
- Is there a clinical need to compare assessments across different visit types?

**Running Kinematics and Kinetics**

Although Running_Kinematics and Running_Kinetics have separate comparison options, the existing running Interpretation Report appears to use the corresponding Gait comparison selections.

Should running assessments have independent comparison selections?

**Metabolic Assessment**

The existing application provides three separate metabolic comparison options. However, the Metabolic Assessment report appears to use only the Gait_Metabolic_Walking and Exercise selection.

Should all three metabolic assessments have independent comparison functionality?

**StepWatch**

Although Gait_StepWatch is available as a comparison option, I could not identify where its selected historical dates are directly used in the standard reports.

Is this comparison option currently used, and should it be retained in the new application?

**Movement Disorder, CPCHILD and Hip Scores**

These assessments do not have separate comparison options on the existing page and generally rely on other comparison selections.

Would independent comparison dates for these assessments be clinically useful?

### 5. Proposed Functionality in the New Application

The new application currently includes a Comparison Dates section on the Visit Home page, along with options for accessing the Compendium Report and Interpretation Report. The Physical Examination – PT Evaluation page also includes an option to view a printable comparison report.

My proposal is to retain the existing comparison capabilities while improving their presentation and accessibility.

| Existing Application | Proposed New Application |
|---|---|
| All 18 comparison options are always displayed. | Display all or only relevant assessments, depending on clinical feedback. |
| Only visit dates are displayed. | Display both visit date and visit type to distinguish visits occurring on the same day. |
| Gray boxes indicate available data. | Provide clearer visual indicators of data availability. |
| Testing condition descriptions appear when hovering over checkboxes. | Make testing condition descriptions more easily accessible. |
| General comparison dates inherited by individual assessments are not clearly indicated. | Clearly display whether an assessment uses general or individual comparison dates. |
| Additional selections beyond the supported limit may not be retained. | Clearly indicate and enforce the permitted number of comparisons. |
| Comparison dates are managed through a separate page. | Retain the dedicated page and optionally allow comparisons directly within report previews. |

### 6. Proposed Comparison Date Filters Within Reports

In addition to the dedicated Set Comparison Dates page, I would like to understand whether the following functionality would be useful.

**Interpretation Draft PDF**

Provide comparison date selectors above the Interpretation Draft PDF preview, allowing users to change historical comparison dates and view the updated report without navigating back to Visit Home.

The current visit would remain unchanged, while users could select different previous visits for comparison.

Questions:

- Would having comparison date filters directly within the Interpretation Draft PDF preview be useful?
- Should users be able to select only general comparison dates, or also change individual assessment dates and testing conditions?

**Physical Examination – PT Evaluation Report**

Provide comparison date selectors within the printable PT Evaluation Report preview, allowing physical therapists to select previous examinations and review historical findings without leaving the report.

The available comparisons could be relevant to the type of physical examination being reviewed: Gait, Running, Upper Extremity or Movement Disorder.

Questions:

- Would physical therapists prefer to select comparison dates directly within the PT Evaluation Report?
- Should the report initially use the saved comparison dates from Visit Home?
- Should users be able to compare examinations from more than two previous visits?

**Saving Comparison Changes**

If users change comparison dates directly within either report, should those changes:

- Apply temporarily to the report currently being viewed; or
- Update the saved comparison settings used across the application?

This distinction is important because users may want to review different historical findings without changing the established comparison settings for other clinical reports.

### 7. Conclusion

The objective is to preserve the clinically important functionality of the existing application while making historical comparisons easier to understand, select and review.

Before implementing these features, I would appreciate feedback on how the existing comparison functionality is currently used, which comparison options are still necessary, and whether the proposed report-level date filters would improve the clinical workflow.

These findings are based on a review of the existing application's implementation. Feedback from the clinical team will help confirm the intended behavior and ensure that the new application meets the team's clinical requirements.
