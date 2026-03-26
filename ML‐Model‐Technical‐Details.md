# ML Model Technical Details

## Overview
Linear Regression model trained on realistic UAE household water usage scenarios.

**Purpose:** Predict daily water savings based on 9 household water-use features.

---

## Model Architecture

### Type
**Linear Regression** (scikit-learn)

### Why Linear Regression?
- Simple and interpretable
- Fast predictions (real-time feedback)
- Lightweight deployment
- Clear feature relationships

---

## Training Data

### Dataset Size
- **60 realistic household scenarios**
- **Balanced representation** of household types:
  - Young professionals
  - Families with kids
  - Villas with gardens
  - Apartment dwellers
  - Seasonal variations

### Feature Engineering

**Input Features (9):**
1. `kitchen_taps` (0-3) - Kitchen taps closed
2. `bathroom_taps` (0-2) - Bathroom taps closed
3. `outdoor_taps` (0-1) - Outdoor taps closed
4. `shower_minutes` (3-9) - Shower duration
5. `plant_watering` (0-4) - Plant watering instances
6. `washing_machine_cycles` (0-3) - Weekly laundry
7. `car_washes` (0-1) - Car washes
8. `toilet_type` (regular/lowflow) - Toilet efficiency
9. `lawn_method` (drip/sprinkler/none) - Irrigation method

**Output:**
- `water_saved` - Liters saved per day (43-96.4L range)

### Encoding
- **Categorical variables:** LabelEncoder
  - `toilet_type`: regular=0, lowflow=1
  - `lawn_method`: none=0, drip=1, sprinkler=2

---

## Model Performance

### Accuracy
| Metric | Value |
|--------|-------|
| R² Score | 0.97 |
| MAE | ~2.5L |
| RMSE | ~3.2L |

### Test Results
- **Passing Tests:** 4/5 (80%)
- **Real-World Scenarios:** 20/20 tested
- **Prediction Range:** 43L - 96.4L per day

---

## Feature Importance

**How features impact water savings (estimated):**

1. **Shower Duration** (High impact)
   - 1 min longer = ~5-7L more wasted
   - 8+ min showers = significant waste

2. **Tap Management** (High impact)
   - Each closed tap = 10-15L saved
   - Kitchen taps matter most

3. **Lawn Method** (Medium impact)
   - Drip vs Sprinkler = 10-20L difference
   - No lawn = 20-30L saved

4. **Toilet Type** (Medium impact)
   - Lowflow = 5-10L saved daily
   - Adds up quickly

5. **Washing Machine** (Medium impact)
   - Each cycle = 40-80L water
   - Frequency matters

6. **Plant Watering** (Variable)
   - Depends on time of year
   - Drip irrigation much more efficient

7. **Car Washes** (Low-Medium impact)
   - Each wash = 30-50L
   - Seasonal variation

---

## How Predictions Work

### Step-by-Step

**1. User Input**kitchen_taps: 2
bathroom_taps: 1
outdoor_taps: 0
shower_minutes: 5
plant_watering: 2
washing_machine_cycles: 1
car_washes: 0
toilet_type: "lowflow"
lawn_method: "drip"