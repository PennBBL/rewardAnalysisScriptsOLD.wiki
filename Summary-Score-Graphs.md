# **How To Create Summary Score Graphs**

* Run either date-matching script (collapse_data_across_forms_v3.4.R) or append script (append_items.R) so that the output has the desired summary score scale as well as a date-matched diagnosis procedure which is used to form the groups.

* Because the diagnosis variable is very specific may need to edit and combine certain diagnoses together. For example, can group "schizophrenia", "schizoaffective" and "schizophreniform" into one group labeled "PSY". Similarly groups can be separated by mood state (or any other criteria) for example can have two bipolar groups "BPDdep" and "BPDnotdep" depending on their mood state. These types of groupings are usually determined by DW and TS.

(NOTE: Certain groupings, such as Family Members (FM), can cause confusion because the FM group is a study enrollment group and not a diagnosis therefore at the time these graphs were created, only FM with "NoDiagnosis" were grouped into FM. For example, in the SIS scale there are three family members who had a diagnosis of CR and therefore were not included in the FM group. Due to this there is a CR group in the SIS plots)

* After editing the sheets, run the graphing script called "/import/monstrum/Users/adaldal/summaryscore_graphs.R" which creates three different types of graphical outputs for each subscale of EVERY summary score (ex. for bisbas summary scores creates one page of three different plots for each of bistotal, basdrive_total, basreward_total, basfun_total).

1. creates histogram illustrating the distribution of the scores
2. creates a scatterplot illustrating the total number of observations based on the date associated with the summary score
3. creates boxplots determined by diagnosis groups (described above)

* Output has been consolidated into a powerpoint that houses all 153 plots and a correlation matrix that correlates all 153 summary score output measures on the last slide of the power point. The plots and the correlation matrix are also saved individually. The powerpoint, calculation breakdown, individual plots and the actual scales that the scores are calculated from can all be found at the following two paths (one on monstrum and the other on CFN):

1. /import/monstrum/rewardCombined/summaryscores/
  * summaryscorePlots - 153 individual pdf plots for each measure 
  * summaryscoreScales - copies of scales for which summary scores are calculated
  * SummaryScoreGraphs_20160608.pptx - powerpoint of individual plots and corr. matrix
  * summaryscorebreakdown_20160513.docx - describes calculation, scoring and range
  * StudyTasks_ALL_summ_score_tracker_12-2-2015.xlsx - study tracker, notes which scales were from which studies

2. /data/joy/BBL/studies/reward/summaryScores/
  * summaryscorePlots - 153 individual pdf plots for each measure
  * summaryscoreScales - copies of scales for which summary scores are calculated
  * SummaryScoreGraphs_20160608.pptx - powerpoint of individual plots and corr. matrix
  * summaryscorebreakdown_20160513.docx - describes calculation, scoring and range
  * StudyTasks_ALL_summ_score_tracker_12-2-2015.xlsx - study tracker, notes which scales were from which studies

**Additional Notes/Changes:**

1. **MDQ (Mood Disorder Questionnaire) Summary Score:** TS requested that the score include only the 13 subitems in question 1, thereby having the possible range from 0-13 (instead of the previous 0-19, which included questions 2 and 3.

2. **FET (Future Events Task) Summary Score:** The way the scale scoring was described in the original paper (which we implemented ), does not yield a good distribution, it looks like a clinical scale where most people get a zero and there is a long right tail.  Its  a little hard to find papers that use it, because the original paper didn’t give the scale a name, so it gets called by various things (e.g. Future Events Task, Future Events Questionnaire, probably other things) and it itself was adapted from an earlier longer scale with a similar name which some people use.  DW and TS to decide if they want to score it dimensionally the way the PANAS is scored, as an average certainty score for positive events, an average certainty score for negative events, and can consider averages and differences of these if desired.
