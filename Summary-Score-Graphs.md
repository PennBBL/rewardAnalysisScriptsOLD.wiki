# **How To Create Summary Score Graphs**

Run either date-matching script (collapse_data_across_forms_v3.4.R) or append script (append_items.R) so that the output has the desired summary score scale as well as diagnosis.

Because the diagnosis variable is very specific may need to edit and group certain diagnoses together. For example, can group "schizophrenia", "schizoaffective" and "schizophreniform" into one group labeled "PSY". Similarly groups can be separated by mood state (or any other criteria) for example can have two bipolar groups "BPDdep" and "BPDnotdep" depending on their mood state. These types of groupings are usually determined by DW and TS.

After editing the sheets, run the graphing script called "summaryscore_graphs.R"