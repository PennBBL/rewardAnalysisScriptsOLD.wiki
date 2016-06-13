# **How To Create Summary Score Graphs**

Run either date-matching script (collapse_data_across_forms_v3.4.R) or append script (append_items.R) so that the output has the desired summary score scale as well as diagnosis which is used to form the groups.

Because the diagnosis variable is very specific may need to edit and combine certain diagnoses together. For example, can group "schizophrenia", "schizoaffective" and "schizophreniform" into one group labeled "PSY". Similarly groups can be separated by mood state (or any other criteria) for example can have two bipolar groups "BPDdep" and "BPDnotdep" depending on their mood state. These types of groupings are usually determined by DW and TS.

After editing the sheets, run the graphing script called "summaryscore_graphs.R" which creates three different types of graphical outputs for each subscale of EVERY summary score (ex. for bisbas summary scores creates one page of three different plots for each of bistotal, basdrive_total, basreward_total, basfun_total).

1. creates histogram illustrating the distribution of the scores
2. creates a scatterplot illustrating the total number of observations based on the date associated with the summary score
3. creates boxplots determined by diagnosis groups (described above)

Output has been consolidated into a powerpoint that houses all 153 plots and a correlation matrix that correlates all 153 summary score output measures on the last slide of the power point. The plots and the correlation matrix are also saved individually. The powerpoint, calculation breakdown, individual plots and the actual scales that the scores are calculated from can all be found at the following two paths (one on monstrum and the other on CFN):

1. /import/monstrum/rewardCombined/summaryscores/
  * summaryscorePlots - houses the 153 individual plots for each measure and correlation matrix 
  * summaryscoreScales - houses electronic copies of the scales for which summary scores are calculated
  * SummaryScoreGraphs_20160608.ppt - powerpoint with 153 individual plots and correlation matrix
  * StudyTasks_ALL_summ_score_tracker_12-2-2015.xlsx - updated study tracker, notes which scales were from which studies
  * summaryscorebreakdown_20160513.docx - notes the calculation for each measure, describes scoring and possible range
2.
