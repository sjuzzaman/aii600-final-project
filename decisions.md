# Decisions

This file is the history of the project. Append an entry when a choice changes the work: the quantity, the data, the split, the model, the loss, or the action. Leave old entries in place. A later entry can reverse an earlier one. If a result depends on a random draw, record the seed under Why. The split entry records the cutoff date, or the seed and the fraction. The pull request that merges the code names this entry.

## YYYY-MM-DD: short title

- Decision. What you chose.
- Why. The evidence.
- Alternative. What you rejected.
- Revisit. What would change the choice.

## 2026-10-28: Select NYC Taxi Demand Forecasting Project

- **Decision.** Use the NYC TLC Yellow Taxi Trip Records from January through August 2026 to forecast the number of Manhattan taxi pickups per hour. Aggregate individual trip records into 5,832 expected hourly observations. Use January–June for training, July for validation, and August for testing. The model will support decisions about hourly taxi allocation in Manhattan.

- **Why.** The eight monthly datasets contain 29,703,355 trip records with pickup timestamps and location identifiers needed for hourly forecasting. Eight months provide more observations and seasonal variation than a three-month dataset. A chronological split preserves the order of observations and allows evaluation on future data. Training ends June 30, validation ends July 31, and testing covers August 1–31, 2026. No random seed is required.

- **Alternative.** Use only January–March 2026 or randomly divide observations into training and testing sets. The shorter period was rejected because it provides less seasonal variation. Random splitting was rejected because it does not reflect how the model would be used to forecast future demand.

- **Revisit.** Reconsider the time period or split if the datasets contain substantial missing or invalid records, if the model performs poorly on later months, or if additional historical data is needed to account for seasonal patterns.

## 2026-11-5: Chronological train, validation, and test split

- **Decision.** Divide the hourly Manhattan taxi pickup dataset chronologically, using January 1 through June 30, 2026, for training; July 1 through July 31, 2026, for validation; and August 1 through August 31, 2026, for testing.
- **Why.** The project forecasts future hourly taxi demand using historical pickup activity. A chronological split preserves the order of observations and prevents future periods from being included in the training data. July provides a separate period for model selection, while August provides an independent final evaluation.
- **Alternative.** A random train-test split was considered but rejected because it would mix earlier and later observations and could produce overly optimistic estimates of forecasting performance.
- **Revisit.** Reconsider the split if more months of data become available or if the model requires evaluation across multiple historical forecast periods.


## 2026-11-7: Seasonal Naive Forecasting Baseline

- **Decision.** Use a seasonal naive forecasting method that predicts hourly Manhattan yellow taxi pickups based on the observed pickup count during the same hour seven days earlier.
- **Why.** Taxi demand is expected to follow recurring daily and weekly patterns. A seasonal naive baseline provides a simple benchmark for evaluating whether more complex machine learning models improve forecasting performance.
- **Alternative.** Predicting the overall average hourly demand was considered but rejected because it does not account for variations associated with different hours and weekdays.
- **Revisit.** Reconsider the baseline if exploratory analysis shows weak weekly patterns or if alternative simple forecasting methods produce lower prediction errors.


## 2026-11-8: Random Forest Regression Model

- **Decision.** Use a Random Forest Regressor to forecast hourly Manhattan yellow taxi pickups. The model uses calendar features and historical pickup counts from one hour, 24 hours, and 168 hours earlier. Train on January–June 2026, select hyperparameters using July validation performance, and reserve August for final testing.
- **Why.** Random Forest can model nonlinear relationships between previous pickup activity, time of day, and weekly demand patterns. It can capture interactions among features without requiring a predefined linear relationship. Mean Absolute Error (MAE), measured in pickups per hour, is used for initial model selection. A fixed random seed of 42 is used for reproducibility.
- **Alternative.** Linear Regression was considered as a simpler model but was not selected for the initial experiment because it would require explicit feature transformations and interactions to represent complex demand patterns.
- **Revisit.** Reconsider the model if it fails to outperform the seasonal naive baseline on validation data, if it performs poorly on August test data, or if another approach provides better forecasting accuracy or lower operational decision costs.

## 2026-11-8: Asymmetric Taxi Allocation Decision Loss

- **Decision.** Evaluate the Seasonal Naive Baseline and Random Forest using an asymmetric taxi-allocation loss function. Assume each taxi can serve two pickups per hour, each pickup exceeding available capacity costs \$15, and unused taxi capacity costs $8 per taxi-hour. Use July validation residuals to calibrate an allocation adjustment and evaluate the resulting decisions on August test data.
- **Why.** Underestimating taxi demand is assumed to be more expensive than overestimating demand because insufficient capacity may cause missed trips and lost revenue. The asymmetric loss function incorporates both shortage costs and excess capacity costs. The values are illustrative rather than estimates of actual NYC fleet expenses. Using the same assumptions for both forecasting methods allows a consistent comparison of operational decisions.
- **Alternative.** Evaluate the models only using forecasting metrics such as MAE and RMSE, or allocate taxis directly from the predicted demand without a safety adjustment. These alternatives do not fully account for the assumed difference between shortage and excess-capacity costs.
- **Revisit.** Reconsider the loss assumptions if actual taxi operating costs, vehicle utilization rates, or passenger demand information become available. Reevaluate the allocation rule if different cost ratios substantially change the results.


## 2026-11-15: Residual Bootstrap Simulation Check

- **Decision.** Use a residual-bootstrap simulation to generate 500 synthetic August hourly taxi-demand series from the fitted Random Forest predictions and July validation residuals. Use random seed 42.

- **Why.** Random Forest provides point predictions rather than a complete probability distribution. Sampling historical residuals allows the project to examine whether simulated demand resembles actual demand in its mean, variability, and daily patterns without fitting the simulation to August observations.

- **Alternative.** A Poisson-based simulation was considered but not selected because it would impose a variance structure that may not adequately represent hourly taxi-demand variability.

- **Revisit.** Reconsider the approach if simulated variability or coverage differs substantially from observed August outcomes, or if a time-dependent or heteroskedastic simulation model produces more realistic results.



## 2026-11-15: Residual Diagnostics and Prediction Interval Calibration

- **Decision.** Evaluate Random Forest residuals using August 2026 observations and construct approximate 90% prediction intervals using absolute errors from July validation data. Examine overall interval coverage, coverage by hour of day, and forecast errors across demand levels.

- **Why.** Forecasting accuracy alone does not indicate how reliable individual predictions are. Residual diagnostics reveal systematic errors, while prediction intervals help quantify uncertainty around hourly taxi-demand forecasts. The July residuals provide an uncertainty estimate without fitting the interval threshold directly to August outcomes.

- **Alternative.** Use only MAE and RMSE to evaluate forecasting reliability, or estimate uncertainty from the individual Random Forest trees. These alternatives were not selected because they do not directly provide an empirically calibrated interval based on held-out prediction errors.

- **Revisit.** Reconsider the calibration method if August interval coverage differs substantially from the nominal 90% target, if residual patterns indicate systematic bias, or if additional data permit a separate calibration period and more robust time-series uncertainty methods.


## 2026-11-16: Taxi Allocation Cost Sensitivity Analysis

- **Decision.** Evaluate the sensitivity of taxi-allocation decisions to assumed unmet-demand costs of \$5, \$10, \$15, \$20, and \$25 per pickup, while holding idle-capacity cost at \$8 per taxi-hour and service rate at two pickups per taxi-hour.

- **Why.** The operating-cost assumptions are illustrative rather than observed business expenses. Testing different shortage costs determines how strongly recommended taxi allocations and the comparison between Random Forest and Seasonal Naive depend on these assumptions. Safety adjustments are recalibrated using July validation residuals for every scenario, and decision losses are evaluated using August test data.

- **Alternative.** Evaluate only the original \$15 shortage-cost assumption. This was rejected because a single scenario would not show whether the allocation recommendation remains useful under different operating conditions.

- **Revisit.** Reconsider the sensitivity scenarios if actual taxi operating costs, passenger shortage penalties, or service-rate information become available.


## 2026-11-16: Perfect-Information Benchmark for Decision Value

- **Decision.** Evaluate the remaining potential value of better taxi-demand information using a perfect-information benchmark. For every August 2026 hour, calculate the whole-number taxi allocation that minimizes the asymmetric operating-loss function when actual pickup demand is known.

- **Why.** Comparing Random Forest with Seasonal Naive measures the improvement achieved by the forecasting model, but it does not establish how much additional improvement might be possible. The perfect-information benchmark provides an idealized lower bound on operating loss and a measure of the remaining opportunity to improve predictions and decisions.

- **Alternative.** Report only the Random Forest's reduction in decision loss compared with Seasonal Naive. This was not selected as the sole value measure because it does not quantify the remaining gap to ideal allocation.

- **Revisit.** Reconsider the benchmark if actual taxi service rates, operating costs, unmet passenger demand, or more detailed fleet constraints become available.


## 2026-11-18: Final Hourly Taxi Allocation Action

- **Decision.** Use the Random Forest forecast to set the hourly Manhattan taxi allocation. Add the July-calibrated safety adjustment of 231.17 pickups to the predicted demand, restrict adjusted demand to zero or more, divide by the assumed service rate of two pickups per taxi-hour, and round up to a whole number of taxis. The action rule is `a_t = ceil(max(0, y_hat_t + 231.17) / 2)`. Treat this as an hourly capacity-planning recommendation rather than a neighborhood-level dispatch instruction.

- **Why.** The safety adjustment is the 78.95th-percentile July validation residual implied by the assumed shortage and idle-capacity costs. On the untouched August test set, this Random Forest rule reduced estimated mean decision loss from \$3,897.28 per hour for the seasonal-naive rule to $2,382.85 per hour, a 38.86% reduction. It produced a modeled capacity shortfall in 115 of 744 August hours, or 15.46%; when a shortfall occurred, recorded pickups exceeded modeled capacity by an average of 452.04 pickups. These results support using the Random Forest rule while recognizing that it does not eliminate shortage risk.

- **Alternative.** Use the seasonal-naive forecast with its 540-pickup safety adjustment, allocate directly from the Random Forest point forecast without a safety adjustment, or allocate enough taxis to cover the upper bound of the 90% prediction interval. The seasonal-naive rule was rejected because it had substantially higher held-out decision loss. The unadjusted forecast was rejected because it ignores the higher assumed cost of insufficient capacity. The upper prediction bound was rejected as the default action because it targets forecast coverage rather than the stated asymmetric operating-loss minimum and would generally allocate more excess capacity.

- **Revisit.** Recalculate the rule if measured fleet costs replace the illustrative \$15 shortage cost and \$8 idle-taxi cost, if the service rate differs materially from two pickups per taxi-hour, if the tolerated shortage probability changes, or if performance deteriorates outside August 2026. Also revisit the action if zone-level vehicle locations, traffic, driver availability, or direct measurements of unmet passenger demand become available.
