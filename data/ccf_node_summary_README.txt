Node_Summary_Tau_JRP_Agreement_<thr>_node.500.csv  -- one row per node (500 nodes)
Built by R_Scripts/MainRun_Surge.Precip/Extra.Analysis/EC_CCF_NodeSummary_CSV_Vr01.R
from Data/JRP_<thr>/<TW>/Combined_Approaches_<TW>_node.500.rds (4 RCP8.5 RCMs: CanESM2-CanRCM4,
CanESM2-CRCM5, GFDL-ESM2M-WRF, MPI-ESM-MR-CRCM5).

Node columns: node_id, zone (West <42N, Northwest 42-48N, British Columbia 48-54.5N, Alaska >54.5N), latitude, longitude

Other columns are named <method>_<period>_<metric>
  method : BMsurge  = block maxima of surge, concurrent precip (AMS-P in the scripts)
           BMprecip = block maxima of precip, concurrent surge (AMP-S)
           POT      = peaks over threshold
  period : base = 2006-2025, TW2 = 2031-2050, TW3 = 2061-2080, TW4 = 2080-2099

  metric :
  n_models          number of models with valid values (4 everywhere)
  tau_mmm           multi-model mean of empirical Kendall's tau
  tau_sd            standard deviation of tau across the 4 models
  tau_signagree     number of models (0-4) whose tau has the same sign as tau_mmm
  jrp_median        joint return period (years), median of the 4 models. A median is used
                    instead of a mean because single-model JRPs can be extremely large
                    (up to ~1e16 yr), which makes an arithmetic mean meaningless; the paper
                    figures also use the median.
  jrp_log10sd       standard deviation of log10(JRP) across models (spread in orders of magnitude)
  jrp_chg_mmm_pct   (future periods only) mean of the per-model % changes in JRP relative to the
                    baseline, capped at +300% (same definition as Step 5 / the paper maps)
  jrp_chg_signagree (future periods only) number of models (0-4) whose JRP change has the
                    same sign as jrp_chg_mmm_pct
