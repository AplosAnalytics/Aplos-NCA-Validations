# Traceability Matrix For Aplos NCA Validation Tool

## Overview

Aplos NCA calculates PK parameter using non-compartmental analysis methods. This document is a traceability matrix for all PK parameters calculated by Aplos NCA. The six (6) different scenarios included in the validation tool are:

| Scenario | Validation Test Case |
| --- | --- |
| Extravascular Single Dose | Test Case 1 |
| IV Bolus Single Dose | Test Case 2 |
| IV Infusion Single Dose | Test Case 3 |
| Extravascular Steady State | Test Case 4 |
| IV Bolus Steady State | Test Case 5 |
| IV Infusion Steady State | Test Case 6 |

The following sections include the Traceability Matrix for all PK parameters calculated by Aplos NCA and the Test Case in the Validation tool which is used to confirm that calculations are accurate. Following the Traceability Matrix, a table with the description of each parameter calculation is included for each of the 6 test cases.

## Traceability Matrix

The PK parameters calculated are listed with the common name and the parameter code. The parameter code will match the output from the Aplos NCA validation. The PK parameters are listed in alphabetical order by parameter name. An “X” means that the parameter is calculated in that Test Case.

| Parameter Name | Parameter Code | Test Case 1 | Test Case 2 | Test Case 3 | Test Case 4 | Test Case 5 | Test Case 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Accumulation index | Acc_index |  |  |  | X | X | X |
| AUC all linear | AUC_all_lin | X |  | X | X |  | X |
| AUC all linear C0 | AUC_all_lin_C0 |  | X |  |  | X |  |
| AUC all linear C0/Dose | AUC_all_lin_C0_D |  | X |  |  | X |  |
| AUC all linear/Dose | AUC_all_lin_D | X |  | X | X |  | X |
| AUC all linlog | AUC_all_log | X |  | X | X |  | X |
| AUC all linlog C0 | AUC_all_log_C0 |  | X |  |  | X |  |
| AUC all linlog C0/Dose | AUC_all_log_C0_D |  | X |  |  | X |  |
| AUC all linlog/Dose | AUC_all_log_D | X |  | X | X |  | X |
| AUC infinity linear | AUC_inf_lin | X |  | X |  |  |  |
| AUC infinity linear C0 | AUC_inf_lin_C0 |  | X |  |  |  |  |
| AUC infinity linear C0/Dose | AUC_inf_lin_C0_D |  | X |  |  |  |  |
| AUC infinity linear/Dose | AUC_inf_lin_D | X |  | X |  |  |  |
| AUC infinity linlog | AUC_inf_log | X |  | X |  |  |  |
| AUC infinity linlog C0 | AUC_inf_log_C0 |  | X |  |  |  |  |
| AUC infinity linlog C0/Dose | AUC_inf_log_C0_D |  | X |  |  |  |  |
| AUC infinity linlog/Dose | AUC_inf_log_D | X |  | X | X |  | X |
| AUC last linear | AUC_last_lin | X |  | X | X |  | X |
| AUC last linear C0 | AUC_last_lin_C0 |  | X |  |  | X |  |
| AUC last linear C0/Dose | AUC_last_lin_C0_D |  | X |  |  | X |  |
| AUC last linear/Dose | AUC_last_lin_D | X |  | X | X |  | X |
| AUC last linlog | AUC_last_log | X |  | X | X |  | X |
| AUC last linlog C0 | AUC_last_log_C0 |  | X |  |  | X |  |
| AUC last linlog C0/Dose | AUC_last_log_C0_D |  | X |  |  | X |  |
| AUC last linlog/Dose | AUC_last_log_D | X |  | X | X |  | X |
| AUC Tau linear | AUC_tau_lin |  |  |  | X |  | X |
| AUC Tau linear C0 | AUC_tau_lin_C0 |  |  |  |  | X |  |
| AUC Tau linear C0/Dose | AUC_tau_lin_C0_D |  |  |  |  | X |  |
| AUC Tau linear/Dose | AUC_tau_lin_D |  |  |  | X |  | X |
| AUC Tau linlog | AUC_tau_log |  |  |  | X |  | X |
| AUC Tau linlog C0 | AUC_tau_log_C0 |  |  |  |  | X |  |
| AUC Tau linlog C0/Dose | AUC_tau_log_C0_D |  |  |  |  | X |  |
| AUMC all linear | AUMC_all_lin | X |  | X | X |  | X |
| AUMC all linlog | AUMC_all_log | X |  | X | X |  | X |
| AUMC infinity linear | AUMC_inf_lin | X |  | X |  |  |  |
| AUMC infinity linear C0 | AUMC_inf_lin_C0 |  | X |  |  |  |  |
| AUMC infinity linlog | AUMC_inf_log | X |  | X |  |  |  |
| AUMC infinity linlog | AUMC_inf_log_C0 |  | X |  |  |  |  |
| AUMC last linear | AUMC_last_lin | X |  | X | X |  | X |
| AUMC last linear C0 | AUMC_last_lin_C0 |  | X |  |  | X |  |
| AUMC last linlog | AUMC_last_log | X |  | X | X |  | X |
| AUMC last linlog C0 | AUMC_last_log_C0 |  | X |  |  | X |  |
| AUMC Tau linear | AUMC_tau_lin |  |  |  | X |  | X |
| AUMC Tau linear C0 | AUMC_tau_lin_C0 |  |  |  |  | X |  |
| AUMC Tau linlog | AUMC_tau_log |  |  |  | X |  | X |
| AUMC Tau linlog C0 | AUMC_tau_log_C0 |  |  |  |  | X |  |
| Average concentration linear | Cavg_lin |  |  |  | X | X | X |
| Average concentration linlog | Cavg_log |  |  |  | X | X | X |
| C0 | C0 |  | X |  |  | X |  |
| CL linear | CL_lin |  |  | X |  |  |  |
| CL linear | CL_lin_C0 |  | X |  |  |  |  |
| CL linlog | CL_log |  |  | X |  |  |  |
| CL linlog | CL_log_C0 |  | X |  |  |  |  |
| CL/F linear | CL_f_lin | X |  |  |  |  |  |
| CL/F linlog | CL_f_log | X |  |  |  |  |  |
| CLss linear | CLss_lin |  |  |  |  | X | X |
| CLss linlog | CLss_log |  |  |  |  | X | X |
| CLss/F linear | CLss_F_lin |  |  |  | X |  |  |
| CLss/F linlog | CLss_F_log |  |  |  | X |  |  |
| Cmax/Dose | Cmax_D | X |  | X | X |  | X |
| Dose | Dose | X | X | X | X | X | X |
| Duration of infusion | Inf_dur |  |  | X |  |  | X |
| End of dosing interaval | end_interval |  |  |  | X | X | X |
| End of infusion | Inf_end |  |  | X |  |  | X |
| Fluctuation linear | Fluct_lin |  |  |  | X | X | X |
| Fluctuation linlog | Fluct_log |  |  |  | X | X | X |
| Fluctuation Tau linear | Fluct_tau_lin |  |  |  | X | X | X |
| Fluctuation Tau linlog | Fluct_tau_log |  |  |  | X | X | X |
| Infusion rate | Inf_rate |  |  | X |  |  | X |
| Lag time | Tlag | X |  |  |  |  |  |
| Last measurable concentration | Clast | X | X | X | X | X | X |
| Maximum concentration | Cmax | X |  | X | X | X | X |
| Minimum concentration | Cmin | X |  |  | X | X | X |
| MRT last linear | MRT_last_lin | X |  | X |  |  |  |
| MRT last linear C0 | MRT_last_lin_C0 |  | X |  |  | X |  |
| MRT last linlog | MRT_last_log | X |  | X |  |  |  |
| MRT last linlog | MRT_last_log_C0 |  | X |  |  |  |  |
| MRT linear | MRT_lin | X |  | X | X | X | X |
| MRT linear | MRT_lin_C0 |  | X |  |  |  |  |
| MRT linlog | MRT_log | X |  | X | X | X | X |
| MRT linlog | MRT_log_C0 |  | X |  |  |  |  |
| Number of BLQ samples | N_blq | X | X | X | X | X | X |
| Number of data points in terminal slope calculation | kel_n | X | X | X | X | X | X |
| Number of missing samples | N_miss | X | X | X | X | X | X |
| Number of samples | N_samp | X | X | X | X | X | X |
| Partial AUC from C0 linear | pAUC_C0_lin |  | X |  |  | X |  |
| Partial AUC from C0 linlog | pAUC_C0_log |  | X |  |  | X |  |
| Percent AUC extrapolated to C0 linear | AUC_extrap_C0_lin |  | X |  |  | X |  |
| Percent AUC extrapolated to C0 linlog | AUC_extrap_C0_log |  | X |  |  | X |  |
| Percent extrapolated AUC infinity linear | AUC_inf_lin_extrap | X |  | X |  |  |  |
| Percent extrapolated AUC infinity linear C0 | AUC_inf_lin_C0_extrap |  | X |  |  |  |  |
| Percent extrapolated AUC infinity linlog | AUC_inf_log_extrap | X |  | X |  |  |  |
| Percent extrapolated AUC infinity linlog C0 | AUC_inf_log_C0_extrap |  | X |  |  |  |  |
| Percent extrapolated AUC Tau linear | AUC_tau_lin_extrap |  |  |  | X |  | X |
| Percent extrapolated AUC Tau linear C0 | AUC_tau_lin_C0_extrap |  |  |  |  | X |  |
| Percent extrapolated AUC Tau linlog | AUC_tau_log_extrap |  |  |  | X |  | X |
| Percent extrapolated AUC Tau linlog C0 | AUC_tau_log_C0_extrap |  |  |  |  | X |  |
| Percent extrapolated AUMC infinity linear | AUMC_inf_lin_extrap | X |  | X |  |  |  |
| Percent extrapolated AUMC infinity linear C0 | AUMC_inf_lin_C0_extrap |  | X |  |  |  |  |
| Percent extrapolated AUMC infinity linlog | AUMC_inf_log_extrap | X |  | X |  |  |  |
| Percent extrapolated AUMC infinity linlog C0 | AUMC_inf_log_C0_extrap |  | X |  |  |  |  |
| Start of infusion | Inf_start |  |  | X |  |  | X |
| Swing | Swing |  |  |  | X | X | X |
| Swing with Ctau | Swing_Tau |  |  |  | X | X | X |
| Tau | tau |  |  |  | X | X | X |
| Terminal half life | kel_thalf | X | X | X | X | X | X |
| Terminal slope | kel | X | X | X | X | X | X |
| Terminal slope adjusted r-squared | kel_adjr2 | X | X | X | X | X | X |
| Terminal slope group | group | X | X | X | X | X | X |
| Terminal slope intercept | intercept | X | X | X | X | X | X |
| Terminal slope lower time point | kel_low | X | X | X | X | X | X |
| Terminal slope r-squared | kel_r2 | X | X | X | X | X | X |
| Terminal slope span | kel_span | X | X | X | X | X | X |
| Terminal slope upper time point | kel_upper | X | X | X | X | X | X |
| Time of Clast | Tlast | X | X | X | X | X | X |
| Time of Cmax | Tmax | X |  | X | X | X | X |
| Time of Cmin | Tmin | X |  |  | X | X | X |
| Time of Dose | Dose_time | X |  | X | X | X | X |
| Trough concentration | Ctau |  |  |  | X | X | X |
| Vss linear | Vss_lin |  |  | X |  |  | X |
| Vss linear | Vss_lin_C0 |  | X |  |  | X |  |
| Vss linlog | Vss_log |  |  | X |  |  | X |
| Vss linlog | Vss_log_C0 |  | X |  |  | X |  |
| Vz linear | Vz_lin |  |  | X |  |  |  |
| Vz linear | Vz_lin_C0 |  | X |  |  | X |  |
| Vz linlog | Vz_log |  |  | X |  |  |  |
| Vz linlog | Vz_log_C0 |  | X |  |  | X |  |
| Vz/F linear | Vz_f_lin | X |  |  | X |  | X |
| Vz/F linlog | Vz_f_log | X |  |  | X |  | X |

## PK Parameter Calculations

### Test Case 1

These PK parameters are calculated for an extravascular single dose.

| Parameter Name | Parameter Code | Description |
| --- | --- | --- |
| AUC all linear | AUC_all_lin | Sum of partial AUC values for all time points using the linear method. |
| AUC all linear/Dose | AUC_all_lin_D |  |
| AUC all linlog | AUC_all_log | Sum of partial AUC values for all time points using the linear up log down method. |
| AUC all linlog/Dose | AUC_all_log_D |  |
| AUC infinity linear | AUC_inf_lin |  |
| AUC infinity linear/Dose | AUC_inf_lin_D |  |
| AUC infinity linlog | AUC_inf_log |  |
| AUC infinity linlog/Dose | AUC_inf_log_D |  |
| AUC last linear | AUC_last_lin | Sum of partial AUC values from time of dose administration through Tlast using the linear method. |
| AUC last linear/Dose | AUC_last_lin_D |  |
| AUC last linlog | AUC_last_log | Sum of partial AUC values from time of dose administration through Tlast using the linear up log down method. |
| AUC last linlog/Dose | AUC_last_log_D |  |
| AUMC all linear | AUMC_all_lin | Sum of partial AUMC values for all time points using the linear method. |
| AUMC all linlog | AUMC_all_log | Sum of partial AUMC values for all time points using the linear up log down method. |
| AUMC infinity linear | AUMC_inf_lin |  |
| AUMC infinity linlog | AUMC_inf_log |  |
| AUMC last linear | AUMC_last_lin | Sum of partial AUMC values from time of dose administration through Tlast using the linear method. |
| AUMC last linlog | AUMC_last_log | Sum of partial AUMC values from time of dose administration through Tlast using the linear up log down method. |
| CL/F linear | CL_f_lin |  |
| CL/F linlog | CL_f_log |  |
| Cmax/Dose | Cmax_D |  |
| Dose | Dose | Dose amount |
| Lag time | Tlag | Value in time column that corresponds to the last concentration with a value of 0 after the dose administration time but before the first analyzed concentration value greater than zero. |
| Last measurable concentration | Clast | Analyzed concentration value greater than zero with the largest associated time value. |
| Maximum concentration | Cmax | Maximum concentration value in the analyzed concentration column. |
| Minimum concentration | Cmin | Minimum concentration value in the analyzed concentration column. |
| MRT last linear | MRT_last_lin |  |
| MRT last linlog | MRT_last_log |  |
| MRT linear | MRT_lin |  |
| MRT linlog | MRT_log |  |
| Number of BLQ samples | N_blq | Total number of observed concentrations reported as "BLQ" |
| Number of data points in terminal slope calculation | kel_n | Number of samples included in the terminal slope calculation. |
| Number of missing samples | N_miss | Total number of observed concentrations reported as "Missing" |
| Number of samples | N_samp | Total number of records in the observed concentration column. Observations that are below the limit of quantitation (BLQ) are counted, but missing observations are not counted. |
| Percent extrapolated AUC infinity linear | AUC_inf_lin_extrap |  |
| Percent extrapolated AUC infinity linlog | AUC_inf_log_extrap |  |
| Percent extrapolated AUMC infinity linear | AUMC_inf_lin_extrap |  |
| Percent extrapolated AUMC infinity linlog | AUMC_inf_log_extrap |  |
| Terminal half life | kel_thalf |  |
| Terminal slope | kel | Negative of estimated slope by linear regression of the natural log-transformed analyzed concentrations and the time of each observation. |
| Terminal slope adjusted r-squared | kel_adjr2 |  |
| Terminal slope group | group | Group number for each estimated terminal slope. For each profile at least one terminal slope is calculated. All parameters that are dependent on estimation of the terminal slope are also calculated and given the same group number. |
| Terminal slope intercept | intercept | Intercept of linear regression. |
| Terminal slope lower time point | kel_low | Smallest time value used to calculate the terminal slope. |
| Terminal slope r-squared | kel_r2 | r2 value from terminal slope linear regression. |
| Terminal slope span | kel_span |  |
| Terminal slope upper time point | kel_upper | Largest time value used to calculate the terminal slope. |
| Time of Clast | Tlast | Value in the time column the corresponds to Clast. |
| Time of Cmax | Tmax | Value in time column that corresponds to the maximum concentration. If there are two identical values at the maximum concentration, the earliest time is reported. |
| Time of Cmin | Tmin | Value in time column that corresponds to the minimum concentration. If there are two identical values at the minimum concentration, the earliest time is reported. |
| Time of Dose | Dose_time | Time of dose administration |
| Vz/F linear | Vz_f_lin |  |
| Vz/F linlog | Vz_f_log |  |

### Test Case 2

These PK parameters are calculated for an IV bolus single dose.

| Parameter Name | Parameter Code | Description |
| --- | --- | --- |
| AUC all linear C0 | AUC_all_lin_C0 | Sum of partial AUC values for all time points including C0 using the linear method. |
| AUC all linear C0/Dose | AUC_all_lin_C0_D |  |
| AUC all linlog C0 | AUC_all_log_C0 | Sum of partial AUC values for all time points including C0 using the linear up log down method. |
| AUC all linlog C0/Dose | AUC_all_log_C0_D |  |
| AUC infinity linear C0 | AUC_inf_lin_C0 |  |
| AUC infinity linear C0/Dose | AUC_inf_lin_C0_D |  |
| AUC infinity linlog C0 | AUC_inf_log_C0 |  |
| AUC infinity linlog C0/Dose | AUC\_inf\_log\_C0\_D |  |
| AUC last linear C0 | AUC_last_lin_C0 | Sum of partial AUC values from time of dose administration (C0) through Tlast using the linear method. |
| AUC last linear C0/Dose | AUC_last_lin_C0_D |  |
| AUC last linlog C0 | AUC_last_log_C0 | Sum of partial AUC values from time of dose administration (C0) through Tlast using the linear up log down method. |
| AUC last linlog C0/Dose | AUC_last_log_C0_D |  |
| AUMC infinity linear C0 | AUMC_inf_lin_C0 |  |
| AUMC infinity linlog C0 | AUMC_inf_log_C0 |  |
| AUMC last linear C0 | AUMC_last_lin_C0 | Sum of partial AUMC values from time of dose administration (C0) through Tlast using the linear method. |
| AUMC last linlog C0 | AUMC_last_log_C0 | Sum of partial AUMC values from time of dose administration (C0) through Tlast using the linear up log down method. |
| C0 | C0 | Log-linear extrapolation back to time of dose administration using the first 2 measured concentration time point. |
| CL linear | CL_lin_C0 |  |
| CL linlog | CL_log_C0 |  |
| Dose | Dose | Dose amount |
| Last measurable concentration | Clast | Analyzed concentration value greater than zero with the largest associated time value. |
| MRT last linear | MRT_last_lin_C0 |  |
| MRT last linlog | MRT_last_log_C0 |  |
| MRT linear | MRT_lin_C0 |  |
| MRT linlog | MRT_log_C0 |  |
| Number of BLQ samples | N_blq | Total number of observed concentrations reported as "BLQ" |
| Number of data points in terminal slope calculation | kel_n | Number of samples included in the terminal slope calculation. |
| Number of missing samples | N_miss | Total number of observed concentrations reported as "Missing" |
| Number of samples | N_samp | Total number of records in the observed concentration column. Observations that are |
| Partial AUC from C0 linear | pAUC_C0_lin | Partial area under the curve from C0 to the first measured timepoint using the linear method. |
| Partial AUC from C0 linlog | pAUC_C0_log | Partial area under the curve from C0 to the first measured timepoint using the linear up log down method. |
| Percent AUC extrapolated to C0 linear | AUC_extrap_C0_lin |  |
| Percent AUC extrapolated to C0 linlog | AUC_extrap_C0_log |  |
| Percent extrapolated AUC infinity linear C0 | AUC_inf_lin_C0_extrap | otherwise 0. |
| Percent extrapolated AUC infinity linlog C0 | AUC_inf_log_C0_extrap | otherwise 0. |
| Percent extrapolated AUMC infinity linear C0 | AUMC_inf_lin_C0_extra |  |
| Percent extrapolated AUMC infinity linlog C0 | AUMC_inf_log_C0_extra |  |
| Terminal half life | kel_thalf |  |
| Terminal slope | kel | Negative of estimated slope by linear regression of the natural log-transformed analyzed concentrations and the time of each observation. |
| Terminal slope adjusted r-squared | kel_adjr2 |  |
| Terminal slope group | group | Group number for each estimated terminal slope. For each profile at least one terminal slope is calculated. All parameters that are dependent on estimation of the terminal slope are also calculated and given the same group number. |
| Terminal slope intercept | intercept | Intercept of linear regression. |
| Terminal slope lower time point | kel_low | Smallest time value used to calculate the terminal slope. |
| Terminal slope r-squared | kel_r2 | r2 value from terminal slope linear regression. |
| Terminal slope span | kel_span |  |
| Terminal slope upper time point | kel_upper | Largest time value used to calculate the terminal slope. |
| Time of Clast | Tlast | Value in the time column the corresponds to Clast. |
| Vss linear | Vss_lin_C0 |  |
| Vss linlog | Vss_log_C0 |  |
| Vz linear | Vz_lin_C0 |  |
| Vz linlog | Vz_log_C0 |  |

### Test Case 3

These PK parameters are calculated for an IV infusion single dose.

| Parameter Name | Parameter Code | Description |
| --- | --- | --- |
| AUC all linear | AUC_all_lin | Sum of partial AUC values for all time points using the linear method. |
| AUC all linear/Dose | AUC_all_lin_D |  |
| AUC all linlog | AUC_all_log | Sum of partial AUC values for all time points using the linear up log down method. |
| AUC all linlog/Dose | AUC_all_log_D |  |
| AUC infinity linear | AUC_inf_lin |  |
| AUC infinity linear/Dose | AUC_inf_lin_D |  |
| AUC infinity linlog | AUC_inf_log |  |
| AUC infinity linlog/Dose | AUC_inf_log_D |  |
| AUC last linear | AUC_last_lin | Sum of partial AUC values from time of dose administration through Tlast using the linear method. |
| AUC last linear/Dose | AUC_last_lin_D |  |
| AUC last linlog | AUC_last_log | Sum of partial AUC values from time of dose administration through Tlast using the linear up log down method. |
| AUC last linlog/Dose | AUC_last_log_D |  |
| AUMC all linear | AUMC_all_lin | Sum of partial AUMC values for all time points using the linear method. |
| AUMC all linlog | AUMC_all_log | Sum of partial AUMC values for all time points using the linear up log down method. |
| AUMC infinity linear | AUMC_inf_lin |  |
| AUMC infinity linlog | AUMC_inf_log |  |
| AUMC last linear | AUMC_last_lin | Sum of partial AUMC values from time of dose administration through Tlast using the linear method. |
| AUMC last linlog | AUMC_last_log | Sum of partial AUMC values from time of dose administration through Tlast using the linear up log down method. |
| CL linear | CL_lin |  |
| CL linlog | CL_log |  |
| Cmax/Dose | Cmax_D |  |
| Dose | Dose | Dose amount |
| Duration of infusion | Inf_dur | Duration of infusion |
| End of infusion | Inf_end | End of infusion |
| Infusion rate | Inf_rate | Infusion rate |
| Last measurable concentration | Clast | Analyzed concentration value greater than zero with the largest associated time value. |
| Maximum concentration | Cmax | Maximum concentration value in the analyzed concentration column. |
| MRT last linear | MRT_last_lin |  |
| MRT last linlog | MRT_last_log |  |
| MRT linear | MRT_lin |  |
| MRT linlog | MRT_log |  |
| Number of BLQ samples | N_blq | Total number of observed concentrations reported as "BLQ" |
| Number of data points in terminal slope calculation | kel_n | Number of samples included in the terminal slope calculation. |
| Number of missing samples | N_miss | Total number of observed concentrations reported as "Missing" |
| Number of samples | N_samp | Total number of records in the observed concentration column. Observations that are below the limit of quantitation (BLQ) are counted, but missing observations are not counted. |
| Percent extrapolated AUC infinity linear | AUC_inf_lin_extrap |  |
| Percent extrapolated AUC infinity linlog | AUC_inf_log_extrap |  |
| Percent extrapolated AUMC infinity linear | AUMC_inf_lin_extrap |  |
| Percent extrapolated AUMC infinity linlog | AUMC_inf_log_extrap |  |
| Start of infusion | Inf_start | Start of infusion |
| Terminal half life | kel_thalf |  |
| Terminal slope | kel | Negative of estimated slope by linear regression of the natural log-transformed analyzed concentrations and the time of each observation. |
| Terminal slope adjusted r-squared | kel_adjr2 |  |
| Terminal slope group | group | Group number for each estimated terminal slope. For each profile at least one terminal slope is calculated. All parameters that are dependent on estimation of the terminal slope are also calculated and given the same group number. |
| Terminal slope intercept | intercept | Intercept of linear regression. |
| Terminal slope lower time point | kel_low | Smallest time value used to calculate the terminal slope. |
| Terminal slope r-squared | kel_r2 | r2 value from terminal slope linear regression. |
| Terminal slope span | kel_span |  |
| Terminal slope upper time point | kel_upper | Largest time value used to calculate the terminal slope. |
| Time of Clast | Tlast | Value in the time column the corresponds to Clast. |
| Time of Cmax | Tmax | Value in time column that corresponds to the maximum concentration. If there are two identical values at the maximum concentration, the earliest time is reported. |
| Time of Dose | Dose_time | Time of dose administration |
| Vss linear | Vss_lin |  |
| Vss linlog | Vss_log |  |
| Vz linear | Vz_lin |  |
| Vz linlog | Vz_log |  |

### Test Case 4

These PK parameters are calculated for an extravascular steady-state dose.

| Parameter Name | Parameter Code | Description |
| --- | --- | --- |
| Accumulation index | Acc_index |  |
| AUC all linear | AUC_all_lin | Sum of partial AUC values for all time points using the linear method. |
| AUC all linear/Dose | AUC_all_lin_D |  |
| AUC all linlog | AUC_all_log | Sum of partial AUC values for all time points using the linear up log down method. |
| AUC all linlog/Dose | AUC_all_log_D |  |
| AUC last linear | AUC_last_lin | Sum of partial AUC values from time of dose administration through Tlast using the linear method. |
| AUC last linear/Dose | AUC_last_lin_D |  |
| AUC last linlog | AUC_last_log | Sum of partial AUC values from time of dose administration through Tlast using the linear up log down method. |
| AUC last linlog/Dose | AUC_last_log_D |  |
| AUC Tau linear | AUC_tau_lin | Sum of partial AUC values from time of dose administration through end_interval using the linear method. |
| AUC Tau linear/Dose | AUC_tau_lin_D |  |
| AUC Tau linlog | AUC_tau_log | Sum of partial AUC values from time of dose administration through end_interval using the linear up log down method. |
| AUC Tau linlog/Dose | AUC_inf_log_D |  |
| AUMC all linear | AUMC_all_lin | Sum of partial AUMC values for all time points using the linear method. |
| AUMC all linlog | AUMC_all_log | Sum of partial AUMC values for all time points using the linear up log down method. |
| AUMC last linear | AUMC_last_lin | Sum of partial AUMC values from time of dose administration through Tlast using the linear method. |
| AUMC last linlog | AUMC_last_log | Sum of partial AUMC values from time of dose administration through Tlast using the linear up log down method. |
| AUMC Tau linear | AUMC_tau_lin | Sum of partial AUMC values from time of dose administration through end_interval using the linear method. |
| AUMC Tau linlog | AUMC_tau_log | Sum of partial AUMC values from time of dose administration through end_interval using the linear up log down method. |
| Average concentration linear | Cavg_lin |  |
| Average concentration linlog | Cavg_log |  |
| CLss/F linear | CLss_F_lin |  |
| CLss/F linlog | CLss_F_log |  |
| Cmax/Dose | Cmax_D |  |
| Dose | Dose | Dose amount |
| End of dosing interaval | end_interval | Time of the end of the dosing interval |
| Fluctuation linear | Fluct_lin |  |
| Fluctuation linlog | Fluct_log |  |
| Fluctuation Tau linear | Fluct_tau_lin |  |
| Fluctuation Tau linlog | Fluct_tau_log |  |
| Last measurable concentration | Clast | Analyzed concentration value greater than zero with the largest associated time value. |
| Maximum concentration | Cmax | Maximum concentration value in the analyzed concentration column. |
| Minimum concentration | Cmin | Minimum concentration value in the analyzed concentration column. |
| MRT linear | MRT_lin |  |
| MRT linlog | MRT_log |  |
| Number of BLQ samples | N_blq | Total number of observed concentrations reported as "BLQ" |
| Number of data points in terminal slope calculation | kel_n | Number of samples included in the terminal slope calculation. |
| Number of missing samples | N_miss | Total number of observed concentrations reported as "Missing" |
| Number of samples | N_samp | Total number of records in the observed concentration column. Observations that are below the limit of quantitation (BLQ) are counted, but missing observations are not counted. |
| Percent extrapolated AUC Tau linear | AUC_tau_lin_extrap | otherwise 0 |
| Percent extrapolated AUC Tau linlog | AUC_tau_log_extrap | otherwise 0 |
| Swing | Swing | Reported as missing if Cmin = 0. |
| Swing with Ctau | Swing_Tau | Reported as missing if Ctau = 0. |
| Tau | tau | Dosing interval |
| Terminal half life | kel_thalf |  |
| Terminal slope | kel | Negative of estimated slope by linear regression of the natural log-transformed analyzed concentrations and the time of each observation. |
| Terminal slope adjusted r-squared | kel_adjr2 |  |
| Terminal slope group | group | Group number for each estimated terminal slope. For each profile at least one terminal slope is calculated. All parameters that are dependent on estimation of the terminal slope are also calculated and given the same group number. |
| Terminal slope intercept | intercept | Intercept of linear regression. |
| Terminal slope lower time point | kel_low | Smallest time value used to calculate the terminal slope. |
| Terminal slope r-squared | kel_r2 | r2 value from terminal slope linear regression. |
| Terminal slope span | kel_span |  |
| Terminal slope upper time point | kel_upper | Largest time value used to calculate the terminal slope. |
| Time of Clast | Tlast | Value in the time column the corresponds to Clast. |
| Time of Cmax | Tmax | Value in time column that corresponds to the maximum concentration. If there are two identical values at the maximum concentration, the earliest time is reported. |
| Time of Cmin | Tmin | Value in time column that corresponds to the minimum concentration. If there are two identical values at the minimum concentration, the earliest time is reported. |
| Time of Dose | Dose_time | Time of dose administration |
| Trough concentration | Ctau | Concentration at time equal to end_interval. If an observed value is not available, logarithmic extrapolation using Clast and kel is performed. Reported as 0 if there is a BLQ value at time equal to end_interval. |
| Vz/F linear | Vz_f_lin |  |
| Vz/F linlog | Vz_f_log |  |

### Test Case 5

These PK parameters are calculated for an IV bolus steady-state dose.

| Parameter Name | Parameter Code | Description |
| --- | --- | --- |
| Accumulation index | Acc_index |  |
| AUC all linear C0 | AUC_all_lin_C0 | Sum of partial AUC values for all time points including C0 using the linear method. |
| AUC all linear C0/Dose | AUC_all_lin_C0_D |  |
| AUC all linlog C0 | AUC_all_log_C0 | Sum of partial AUC values for all time points including C0 using the linear up log down method. |
| AUC all linlog C0/Dose | AUC_all_log_C0_D |  |
| AUC last linear C0 | AUC_last_lin_C0 | Sum of partial AUC values from time of dose administration (C0) through Tlast using the linear method. |
| AUC last linear C0/Dose | AUC_last_lin_C0_D |  |
| AUC last linlog C0 | AUC_last_log_C0 | Sum of partial AUC values from time of dose administration (C0) through Tlast using the linear up log down method. |
| AUC last linlog C0/Dose | AUC_last_log_C0_D |  |
| AUC Tau linear C0 | AUC_tau_lin_C0 | Sum of partial AUC values from time of dose administration (C0) through end_interval using the linear method. |
| AUC Tau linear C0/Dose | AUC_tau_lin_C0_D |  |
| AUC Tau linlog C0 | AUC_tau_log_C0 | Sum of partial AUC values from time of dose administration (C0) through end_interval using the linear up log down method. |
| AUC Tau linlog C0/Dose | AUC_tau_log_C0_D |  |
| AUMC last linear C0 | AUMC_last_lin_C0 | Sum of partial AUMC values from time of dose administration (C0) through Tlast using the linear method. |
| AUMC last linlog C0 | AUMC_last_log_C0 | Sum of partial AUMC values from time of dose administration (C0) through Tlast using the linear up log down method. |
| AUMC Tau linear C0 | AUMC_tau_lin_C0 | Sum of partial AUMC values from time of dose administration (C0) through end_interval using the linear method. |
| AUMC Tau linlog C0 | AUMC_tau_log_C0 | Sum of partial AUMC values from time of dose administration (C0) through end_interval using the linear up log down method. |
| Average concentration linear | Cavg_lin |  |
| Average concentration linlog | Cavg_log |  |
| C0 | C0 | Log-linear extrapolation back to time of dose administration using the first 2 measured concentration time point. |
| CLss linear | CLss_lin |  |
| CLss linlog | CLss_log |  |
| Dose | Dose | Dose amount |
| End of dosing interaval | end_interval | Time of the end of the dosing interval |
| Fluctuation linear | Fluct_lin |  |
| Fluctuation linlog | Fluct_log |  |
| Fluctuation Tau linear | Fluct_tau_lin |  |
| Fluctuation Tau linlog | Fluct_tau_log |  |
| Last measurable concentration | Clast | Analyzed concentration value greater than zero with the largest associated time value. |
| Maximum concentration | Cmax | Maximum concentration value in the analyzed concentration column. |
| Minimum concentration | Cmin | Minimum concentration value in the analyzed concentration column. |
| MRT last linear | MRT_last_lin_C0 |  |
| MRT last linlog | MRT_last_lin_C0 |  |
| MRT linear | MRT_lin |  |
| MRT linlog | MRT_log |  |
| Number of BLQ samples | N_blq | Total number of observed concentrations reported as "BLQ" |
| Number of data points in terminal slope calculation | kel_n | Number of samples included in the terminal slope calculation. |
| Number of missing samples | N_miss | Total number of observed concentrations reported as "Missing" |
| Number of samples | N_samp | Total number of records in the observed concentration column. Observations that are |
| Partial AUC from C0 linear | pAUC_C0_lin | Partial area under the curve from C0 to the first measured timepoint using the linear method. |
| Partial AUC from C0 linlog | pAUC_C0_log | Partial area under the curve from C0 to the first measured timepoint using the linear up log down method. |
| Percent AUC extrapolated to C0 linear | AUC_extrap_C0_lin |  |
| Percent AUC extrapolated to C0 linlog | AUC_extrap_C0_log |  |
| Percent extrapolated AUC Tau linear C0 | AUC_tau_lin_C0_extrap | otherwise 0. |
| Percent extrapolated AUC Tau linlog C0 | AUC_tau_log_C0_extrap | A otherwise 0. |
| Swing | Swing | Reported as missing if Cmin = 0. |
| Swing with Ctau | Swing_Tau | Reported as missing if Ctau = 0. |
| Tau | tau | Dosing interval |
| Terminal half life | kel_thalf |  |
| Terminal slope | kel | Negative of estimated slope by linear regression of the natural log-transformed analyzed concentrations and the time of each observation. |
| Terminal slope adjusted r-squared | kel_adjr2 |  |
| Terminal slope group | group | Group number for each estimated terminal slope. For each profile at least one terminal slope is calculated. All parameters that are dependent on estimation of the terminal slope are also calculated and given the same group number. |
| Terminal slope intercept | intercept | Intercept of linear regression. |
| Terminal slope lower time point | kel_low | Smallest time value used to calculate the terminal slope. |
| Terminal slope r-squared | kel_r2 | r2 value from terminal slope linear regression. |
| Terminal slope span | kel_span |  |
| Terminal slope upper time point | kel_upper | Largest time value used to calculate the terminal slope. |
| Time of Clast | Tlast | Value in the time column the corresponds to Clast. |
| Time of Cmax | Tmax | Value in time column that corresponds to the maximum concentration. If there are two identical values at the maximum concentration, the earliest time is reported. |
| Time of Cmin | Tmin | Value in time column that corresponds to the minimum concentration. If there are two identical values at the minimum concentration, the earliest time is reported. |
| Time of Dose | Dose_time | Time of dose administration |
| Trough concentration | Ctau | Concentration at time equal to end_interval. If an observed value is not available, logarithmic extrapolation using Clast and kel is performed. Reported as 0 if there is a BLQ value at time equal to end_interval. |
| Vss linear | Vss_lin_C0 |  |
| Vss linlog | Vss_log_C0 |  |
| Vz linear | Vz_lin_C0 |  |
| Vz linlog | Vz_log_C0 |  |

### Test Case 6

These PK parameters are calculated for an IV infusion steady-state dose.

| Parameter Name | Parameter Code | Description |
| --- | --- | --- |
| Accumulation index | Acc_index |  |
| AUC all linear | AUC_all_lin | Sum of partial AUC values for all time points using the linear method. |
| AUC all linear/Dose | AUC_all_lin_D |  |
| AUC all linlog | AUC_all_log | Sum of partial AUC values for all time points using the linear up log down method. |
| AUC all linlog/Dose | AUC_all_log_D |  |
| AUC last linear | AUC_last_lin | Sum of partial AUC values from time of dose administration through Tlast using the linear method. |
| AUC last linear/Dose | AUC_last_lin_D |  |
| AUC last linlog | AUC_last_log | Sum of partial AUC values from time of dose administration through Tlast using the linear up log down method. |
| AUC last linlog/Dose | AUC_last_log_D |  |
| AUC Tau linear | AUC_tau_lin | Sum of partial AUC values from time of dose administration through end_interval using the linear method. |
| AUC Tau linear/Dose | AUC_tau_lin_D |  |
| AUC Tau linlog | AUC_tau_log | Sum of partial AUC values from time of dose administration through end_interval using the linear up log down method. |
| AUC Tau linlog/Dose | AUC_inf_log_D |  |
| AUMC all linear | AUMC_all_lin | Sum of partial AUMC values for all time points using thelinear method. |
| AUMC all linlog | AUMC_all_log | Sum of partial AUMC values for all time points using the linear up log down method. |
| AUMC last linear | AUMC_last_lin | Sum of partial AUMC values from time of dose administration through Tlast using the linear method. |
| AUMC last linlog | AUMC_last_log | Sum of partial AUMC values from time of dose administration through Tlast using the linear up log down method. |
| AUMC Tau linear | AUMC_tau_lin | Sum of partial AUMC values from time of dose administration through end_interval using the linear method. |
| AUMC Tau linlog | AUMC_tau_log | Sum of partial AUMC values from time of dose administration through end_interval using the linear up log down method. |
| Average concentration linear | Cavg_lin |  |
| Average concentration linlog | Cavg_log |  |
| CLss linear | CLss_lin |  |
| CLss linlog | CLss_log |  |
| Cmax/Dose | Cmax_D |  |
| Dose | Dose | Dose amount |
| Duration of infusion | Inf_dur | Duration of infusion |
| End of dosing interaval | end_interval | Time of the end of the dosing interval |
| End of infusion | Inf_end | End of infusion |
| Fluctuation linear | Fluct_lin |  |
| Fluctuation linlog | Fluct_log |  |
| Fluctuation Tau linear | Fluct_tau_lin |  |
| Fluctuation Tau linlog | Fluct_tau_log |  |
| Infusion rate | Inf_rate | Infusion rate |
| Last measurable concentration | Clast | Analyzed concentration value greater than zero with the largest associated time value. |
| Maximum concentration | Cmax | Maximum concentration value in the analyzed concentration column. |
| Minimum concentration | Cmin | Minimum concentration value in the analyzed concentration column. |
| MRT linear | MRT_lin |  |
| MRT linlog | MRT_log |  |
| Number of BLQ samples | N_blq | Total number of observed concentrations reported as "BLQ" |
| Number of data points in terminal slope calculation | kel_n | Number of samples included in the terminal slope calculation. |
| Number of missing samples | N_miss | Total number of observed concentrations reported as "Missing" |
| Number of samples | N_samp | Total number of records in the observed concentration column. Observations that are below the limit of quantitation (BLQ) are counted, but missing observations are not counted. |
| Percent extrapolated AUC Tau linear | AUC_tau_lin_extrap | otherwise 0. |
| Percent extrapolated AUC Tau linlog | AUC_tau_log_extrap | otherwise 0. |
| Start of infusion | Inf_start | Start of infusion |
| Swing | Swing | Reported as missing if Cmin = 0. |
| Swing with Ctau | Swing_Tau | Reported as missing if Ctau = 0. |
| Tau | tau | Dosing interval |
| Terminal half life | kel_thalf |  |
| Terminal slope | kel | Negative of estimated slope by linear regression of the natural log-transformed analyzed concentrations and the time of each observation. |
| Terminal slope adjusted r-squared | kel_adjr2 |  |
| Terminal slope group | group | Group number for each estimated terminal slope. For each profile at least one terminal slope is calculated. All parameters that are dependent on estimation of the terminal slope are also calculated and given the same group number. |
| Terminal slope intercept | intercept | Intercept of linear regression. |
| Terminal slope lower time point | kel_low | Smallest time value used to calculate the terminal slope. |
| Terminal slope r-squared | kel_r2 | r2 value from terminal slope linear regression. |
| Terminal slope span | kel_span |  |
| Terminal slope upper time point | kel_upper | Largest time value used to calculate the terminal slope. |
| Time of Clast | Tlast | Value in the time column the corresponds to Clast. |
| Time of Cmax | Tmax | Value in time column that corresponds to the maximum concentration. If there are two identical values at the maximum concentration, the earliest time is reported. |
| Time of Cmin | Tmin | Value in time column that corresponds to the minimum concentration. If there are two identical values at the minimum concentration, the earliest time is reported. |
| Time of Dose | Dose_time | Time of dose administration |
| Trough concentration | Ctau | Concentration at time equal to end_interval. If an observed value is not available, logarithmic extrapolation using Clast and kel is performed. Reported as 0 if there is a BLQ value at time equal to end_interval. |
| Vss linear | Vss_lin |  |
| Vss linlog | Vss_log |  |
| Vz/F linear | Vz_f_lin |  |
| Vz/F linlog | Vz_f_log |  |

## Revision History

| Version | Date | Author | Description of change | Approved by |
| --- | --- | --- | --- | --- |
| 1.0 | September 2026 | Aplos Analytics | Initial release |  |
| 1.1 | 16 December 2026 | Aplos Analytics | Added document control and revision history |  |

