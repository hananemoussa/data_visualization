# Global Aid Data: Donors, Recipients, Purposes, and Geographic and Temporal Trends

This is final project for CSE5544 Inr to Data Visualization. Team members: Hanane Moussa, Weijian Qi, Zanming Huang. 
## Overview

This project provides a dashboard to understand international aid flows: Which countries donate vs. receive more? Are there geographic trends for donors vs. recipients? Who gives to whom? How do aid purposes distribute geographically? Have aid purposes changed over time?

## How to run the code

1. **Clone this repository**
   ```bash
   git clone <repository-url>
   cd data_vis_proj
   ```

2. **Obtain the AidData dataset**
   - Download AidData Core Research Release Level 1 v3.1 from [AidData](https://www.aiddata.org/)
   - Extract to `AidDataCore_ResearchRelease_Level1_v3/` directory

3. **Process the data** 
   ```bash
   python scripts/aggregate_aiddata.py
   python scripts/aggregate_temporal.py
   ```

   This generates aggregated JSON files in `data/processed/`

4. **Run the visualization**
   ```bash
   # Start a local web server from the project root directory
   python -m http.server 8001
   ```

   Open `http://localhost:8001/viz/` in your browser
