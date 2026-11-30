<div align="center">
  <h1>🌾 Crop Yield Prediction & Smarter Irrigation Advisory</h1>
  <p>
    <strong>Turning historical Indian crop production, daily rainfall patterns, and soil-nutrient profiles into a practical, condition-based irrigation decision-support system.</strong>
  </p>

  <p>
    <a href="https://sites.google.com/view/krishi-jal/full-page-embed" target="_blank">
      <img src="https://img.shields.io/badge/🌐_Live_Demo-Visit_Web_App-10b981?style=for-the-badge" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Scikit--Learn-ML_Pipeline-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn" />
    <img src="https://img.shields.io/badge/XGBoost-Residual_Boosting-189FDD?style=for-the-badge" alt="XGBoost" />
    <img src="https://img.shields.io/badge/Status-Decision_Support_Ready-22c55e?style=for-the-badge" alt="Status" />
  </p>

  <p>
    <a href="https://sites.google.com/view/krishi-jal/full-page-embed">Live App</a> •
    <a href="#-problem--core-objective">Problem & Objective</a> •
    <a href="#-datasets--inventory">Datasets</a> •
    <a href="#-agronomic-feature-engineering">Feature Engineering</a> •
    <a href="#-modeling--validation-results">Modeling & Results</a> •
    <a href="#-3-tier-irrigation-advisory">Irrigation Advisory</a> •
    <a href="#-repository-structure--usage">Usage</a>
  </p>
</div>

<hr />

<h2 id="-live-interactive-app">🌐 Live Interactive App</h2>

<blockquote>
  <p>
    🚀 <strong>Explore the Interactive Web Application:</strong>
    <a href="https://sites.google.com/view/krishi-jal/full-page-embed" target="_blank"><strong>YOUR_LIVE_WEBSITE_URL_HERE</strong></a>
  </p>
  <p>
    <em>(Replace <code>YOUR_LIVE_WEBSITE_URL_HERE</code> in both places above and in the top badge with your live deployment link.)</em>
  </p>
</blockquote>

<hr />

<h2 id="-problem--core-objective">🎯 Problem & Core Objective</h2>

<p>
  Indian agriculture—especially smallholder farming—depends heavily on monsoon timing, soil conditions, and seasonal variability. A seasonal yield forecast alone is not enough; farmers and agri-extension services need to know <strong>when a dry spell crosses from routine variability into a genuine yield-threatening deficit</strong>.
</p>

<table>
  <thead>
    <tr>
      <th>Traditional Approach</th>
      <th>Limitation</th>
      <th>Our Data-Driven Solution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Fixed Calendar Schedules</strong></td>
      <td>Over-irrigates during normal rainfall, wasting scarce groundwater and diesel pumping costs.</td>
      <td><strong>Condition-Based Advisory Tiers:</strong> Translates local rainfall deficits into <code>Safe</code>, <code>Monitor</code>, and <code>Irrigate Now</code> actions.</td>
    </tr>
    <tr>
      <td><strong>Reactive Visual Judgement</strong></td>
      <td>Intervenes too late after crop stress is already visible, depressing final yield.</td>
      <td><strong>Climatological Dry-Streak Signals:</strong> Tracks consecutive dry days (&lt; 2.5 mm) and seasonal rainfall deviations (&lt; -15%).</td>
    </tr>
    <tr>
      <td><strong>Raw Tabular Regression</strong></td>
      <td>Predicts noisy yields from scratch without accounting for historical district-crop persistence.</td>
      <td><strong>Log-Space Residual Learning:</strong> Anchors predictions on a damped historical yield baseline and models weather/input deltas.</td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="-datasets--inventory">📊 Datasets & Inventory</h2>

<p>
  The pipeline integrates multi-source government agricultural records, daily meteorological tables, and soil-nutrient reference profiles spanning <strong>1997–2020</strong>:
</p>

<table>
  <thead>
    <tr>
      <th>File Name</th>
      <th>Rows</th>
      <th>Period / Scope</th>
      <th>Description & Role in Pipeline</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>train.csv</code></td>
      <td>17,510</td>
      <td>1997 – 2017</td>
      <td>Historical state-crop-season records (<code>Crop</code>, <code>Season</code>, <code>State</code>, <code>Area</code>, <code>Production</code>, <code>Annual_Rainfall</code>, <code>Fertilizer</code>, <code>Pesticide</code>, <code>Yield</code>).</td>
    </tr>
    <tr>
      <td><code>test.csv</code></td>
      <td>2,179</td>
      <td>2018 – 2020</td>
      <td>Held-out forecasting period without <code>Production</code> or <code>Yield</code> to prevent target leakage.</td>
    </tr>
    <tr>
      <td><code>Rainfall Measurements.csv</code></td>
      <td>8,790</td>
      <td>District-Month</td>
      <td>Daily rainfall (mm) from <code>1st</code> to <code>31st</code> per district-month; used to engineer rainy days and max dry streaks.</td>
    </tr>
    <tr>
      <td><code>soil_recommendation.csv</code></td>
      <td>2,200</td>
      <td>22 Crops</td>
      <td>Agronomic reference profiles (<code>N</code>, <code>P</code>, <code>K</code>, <code>pH</code>, <code>temperature</code>, <code>humidity</code>, <code>rainfall</code>) mapped to crops.</td>
    </tr>
    <tr>
      <td><code>crop_production.csv.csv</code></td>
      <td>19,689</td>
      <td>Combined Reference</td>
      <td>Full combined production table verified for row-count integrity against train + test splits.</td>
    </tr>
    <tr>
      <td><code>sample_submission.csv</code></td>
      <td>2,179</td>
      <td>2018 – 2020</td>
      <td>Target submission schema (<code>id</code>, <code>Yield</code> in tonnes/hectare).</td>
    </tr>
  </tbody>
</table>

<details>
  <summary><strong>🧹 Data Cleaning & Outlier Filtering Rules (Click to Expand)</strong></summary>
  <ul>
    <li><strong>Category Normalization:</strong> Stripped leading/trailing whitespace across <code>Crop</code>, <code>Season</code>, and <code>State</code>, and standardized state names (e.g., <code>Jammu &amp; Kashmir</code> → <code>Jammu and Kashmir</code>).</li>
    <li><strong>Invalid Record Removal:</strong> Filtered out 96 training rows where <code>Area &lt;= 0</code> or <code>Production &lt;= 0</code>.</li>
    <li><strong>High-Yield Outlier Handling:</strong> Dropped extreme yield anomalies above <code>30 t/ha</code> while explicitly preserving legitimate high-biomass crops (<code>Sugarcane</code>, <code>Coconut</code>, <code>Banana</code>, and <code>Tapioca</code>).</li>
    <li><strong>Rainfall Placeholder Filtering:</strong> Identified and excluded 791 all-zero placeholder district-month rows before computing seasonal climatologies.</li>
  </ul>
</details>

<hr />

<h2 id="-agronomic-feature-engineering">⚙️ Agronomic Feature Engineering</h2>

<p>
  Rather than relying on raw annual totals, domain-specific agronomic indices were engineered to capture input intensity, moisture persistence, thermal accumulation, and historical yield memory:
</p>

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Engineered Features</th>
      <th>Formula / Construction</th>
      <th>Agronomic Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Input Intensity &amp; Scale</strong></td>
      <td><code>fert_per_ha</code>, <code>pest_per_ha</code>, <code>log_area</code></td>
      <td><code>Fertilizer / Area</code>, <code>Pesticide / Area</code>, <code>log(1 + Area)</code></td>
      <td>Normalizes chemical usage per hectare and compresses heavy area skew.</td>
    </tr>
    <tr>
      <td><strong>Rainfall Anomalies</strong></td>
      <td><code>state_norm_rain</code>, <code>rain_dev_pct</code>, <code>rain_deficit_flag</code></td>
      <td><code>(Actual - State_Normal) / State_Normal × 100</code>; flag if <code>&lt; -15%</code></td>
      <td>Contextualizes local rainfall against state baselines and flags severe deficits.</td>
    </tr>
    <tr>
      <td><strong>Monsoon Climatology</strong></td>
      <td><code>clim_season_rain</code>, <code>clim_rainy_days</code>, <code>clim_max_dry_streak</code></td>
      <td>Season-month aggregates; rainy days (<code>&gt; 2.5 mm</code>); max consecutive dry days (<code>&lt; 2.5 mm</code>)</td>
      <td>Captures intra-seasonal rainfall distribution and dry-spell persistence across <code>Kharif</code>, <code>Rabi</code>, <code>Summer</code>, <code>Autumn</code>, <code>Winter</code>, and <code>Whole Year</code>.</td>
    </tr>
    <tr>
      <td><strong>Soil &amp; Thermal Proxies</strong></td>
      <td><code>soil_adequacy_idx</code>, <code>gdd_est</code>, <code>is_soil_mapped</code></td>
      <td><code>0.25 × (N/120 + P/100 + K/100 + pH_prox)</code>; <code>max(0, T_opt - 10°C) × season_days</code></td>
      <td>Approximates soil nutrient/pH suitability (0–1 scale) and Growing Degree Days (GDD).</td>
    </tr>
    <tr>
      <td><strong>Historical Yield Memory</strong></td>
      <td><code>lag1_yield</code>, <code>lag2_yield</code>, <code>roll3_yield</code>, <code>damped_anchor</code></td>
      <td>Strictly causal <code>shift(1)</code>, <code>shift(2)</code>, 3-yr trailing mean; <code>0.65 × lag1 + 0.35 × roll3</code></td>
      <td>Exploits crop-region persistence without target leakage; dampens single-year weather shocks.</td>
    </tr>
    <tr>
      <td><strong>Year-over-Year Deltas</strong></td>
      <td><code>yoy_rain_diff</code>, <code>yoy_fert_diff</code></td>
      <td>Relative year-over-year percentage change in rainfall and fertilizer/ha</td>
      <td>Gives models directional change signals relative to the prior season.</td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="-modeling--validation-results">🧠 Modeling & Validation Results</h2>

<h3>Residual Learning Strategy</h3>
<p>
  Instead of predicting raw yield from scratch, models predict the <strong>log-space residual deviation</strong> from the historical damped anchor:
</p>

<pre><code>Target Residual:  y_res = log(1 + Yield) - log(1 + Damped_Anchor)
Reconstruction:   Yield_pred = max(0, expm1(y_res_pred + log(1 + Damped_Anchor)))</code></pre>

<ul>
  <li><strong>Temporal Validation Split:</strong> Trained on historical records through <strong>2014</strong> and validated on <strong>2015–2017</strong> to simulate real future forecasting.</li>
  <li><strong>Model Suite:</strong> Random Forest Regressor (300 trees), Gradient Boosting Regressor (Huber loss), XGBoost-MAPE (<code>reg:absoluteerror</code> with inverse-yield sample weights), XGBoost-RMSE (<code>reg:pseudohubererror</code>), plus a specialized <strong>Ridge Regression (<code>α = 10</code>)</strong> model for <code>Coconut</code> scale behavior.</li>
  <li><strong>Ensemble Optimization &amp; Recursive Test Forecasting:</strong> Combined via SLSQP constrained optimization and rolled forward year-by-year across <strong>2018–2020</strong> (2,179 test rows with 0 NaNs).</li>
</ul>

<h3>Validation Performance (Field Crops, Excluding Coconut)</h3>

<table>
  <thead>
    <tr>
      <th>Validation Subset</th>
      <th>Metric</th>
      <th>Naive Lag-1 Baseline</th>
      <th>Blended ML Model</th>
      <th>Impact</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Full Validation Set</strong> (2015–2017)</td>
      <td><strong>RMSE</strong></td>
      <td>2.520 t/ha</td>
      <td><strong>2.451 t/ha</strong></td>
      <td>✅ <strong>-2.74%</strong> error reduction</td>
    </tr>
    <tr>
      <td><strong>Full Validation Set</strong> (2015–2017)</td>
      <td><strong>MAPE</strong></td>
      <td>23.05%</td>
      <td><strong>21.99%</strong></td>
      <td>✅ <strong>-1.06 pp</strong> gain</td>
    </tr>
    <tr>
      <td><strong>Drought Subset</strong> (<code>rain_dev_pct &lt; -10%</code>, n=686)</td>
      <td><strong>RMSE</strong></td>
      <td>1.557 t/ha</td>
      <td>1.566 t/ha</td>
      <td>⚠️ Marginal +0.009 trade-off</td>
    </tr>
    <tr>
      <td><strong>Drought Subset</strong> (<code>rain_dev_pct &lt; -10%</code>, n=686)</td>
      <td><strong>MAPE</strong></td>
      <td>21.71%</td>
      <td><strong>21.19%</strong></td>
      <td>✅ <strong>-0.52 pp</strong> relative error improvement</td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="-3-tier-irrigation-advisory">💧 3-Tier Irrigation Advisory & Simulation</h2>

<p>
  Model forecasts, yield-gap signals, rainfall deviations, and dry-streak risks are translated into a three-tier operational decision layer across the 2,179 test records (2018–2020):
</p>

<table>
  <thead>
    <tr>
      <th>Advisory Tier</th>
      <th>Test Records</th>
      <th>Share</th>
      <th>Simulated Allocation</th>
      <th>Operational Guidance</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>🟢 <strong>Safe</strong></td>
      <td>1,493</td>
      <td>68.5%</td>
      <td><code>0 m³/ha</code></td>
      <td>Adequate moisture/normal rainfall; skip routine pumping to conserve groundwater.</td>
    </tr>
    <tr>
      <td>🟡 <strong>Monitor</strong></td>
      <td>514</td>
      <td>23.6%</td>
      <td><code>600 m³/ha</code></td>
      <td>Moderate anomaly or dry-spell risk; apply intermediate supplemental irrigation.</td>
    </tr>
    <tr>
      <td>🔴 <strong>Irrigate Now</strong></td>
      <td>172</td>
      <td>7.9%</td>
      <td><code>1,200 m³/ha</code></td>
      <td>Yield-threatening rainfall deficit detected; prioritize immediate full irrigation.</td>
    </tr>
  </tbody>
</table>

<h3>Illustrative Water & Pumping Cost Comparison (2018–2020 Simulation)</h3>
<p>
  <em>Assumptions: Fixed schedule = 1,200 m³/ha; Reactive strategy = 1,200 m³/ha if rainfall deviation &lt; -15% else 300 m³/ha; Diesel pumping cost = ₹3.60 per m³.</em>
</p>

<table>
  <thead>
    <tr>
      <th>Irrigation Strategy</th>
      <th>Mean Water Used (m³/ha)</th>
      <th>Water Saved vs. Fixed (m³/ha)</th>
      <th>Water Reduction (%)</th>
      <th>Cost Saved vs. Fixed (₹/ha)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Fixed-Interval Calendar</strong></td>
      <td>1,200.00</td>
      <td>0.00</td>
      <td>0.0%</td>
      <td>₹0.00</td>
    </tr>
    <tr>
      <td><strong>Reactive Deficit-Only</strong></td>
      <td>330.56</td>
      <td>869.44</td>
      <td>72.5%</td>
      <td>₹3,129.97</td>
    </tr>
    <tr>
      <td><strong>ML Condition-Based (Ours)</strong></td>
      <td><strong>236.26</strong></td>
      <td><strong>963.74</strong></td>
      <td><strong>80.3%</strong></td>
      <td><strong>₹3,469.48</strong></td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="-repository-structure--usage">📁 Repository Structure & Usage</h2>

<pre><code>├── data/
│   ├── train.csv                      # Historical crop production & climate data (1997–2017)
│   ├── test.csv                       # Held-out test features (2018–2020)
│   ├── crop_production.csv.csv        # Full combined crop statistics reference
│   ├── Rainfall Measurements.csv      # Daily district-month rainfall records
│   ├── soil_recommendation.csv        # Crop-wise N, P, K, pH & temperature profiles
│   └── sample_submission.csv          # Submission format template
├── notebooks/
│   └── solution_notebook_merged.ipynb # End-to-end EDA, feature engineering, modeling & advisory simulation
├── reports/
│   ├── Crop_Yield_Irrigation_Key_Insights.pptx
│   ├── Crop_Yield_Irrigation_Project_Report.pptx
│   └── Methods_Features_Modelling_and_Irrigation_Advisory.pdf
├── validation_predictions.csv         # Out-of-time validation outputs (2015–2017)
├── submission.csv                     # Final recursive test yield predictions (2018–2020)
└── README.md                          # Project documentation</code></pre>

<h3>Quickstart</h3>

<pre><code># 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME

# 2. Install required dependencies
pip install numpy pandas scikit-learn xgboost scipy matplotlib seaborn jupyter

# 3. Launch the merged end-to-end pipeline notebook
jupyter notebook solution_notebook_merged.ipynb</code></pre>

<hr />

<h2 id="-limitations--future-roadmap">🔭 Limitations & Future Roadmap</h2>

<ul>
  <li><strong>Observed Daily Weather & Soil Telemetry:</strong> Replace crop-profile temperature proxies (GDD) and climatological dry-streak averages with real-time district weather stations, daily T<sub>max</sub>/T<sub>min</sub>, evapotranspiration (ET<sub>0</sub>), and satellite soil moisture.</li>
  <li><strong>Agronomic Field Calibration:</strong> Validate the <code>0 / 600 / 1,200 m³/ha</code> simulated water tiers and ₹3.60/m³ pumping cost assumptions with local Krishi Vigyan Kendra (KVK) agronomists and field trials.</li>
  <li><strong>Drought RMSE Optimization:</strong> Investigate state-specific and drought-year error trade-offs using quantile/focal loss objectives to simultaneously improve both drought RMSE and MAPE.</li>
</ul>

<div align="center">
  <p><sub>Built with Python, Scikit-Learn, XGBoost & Agronomic Domain Engineering • Powered by Public DES & IMD Open Data</sub></p>
</div>
```[cite: 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16]
