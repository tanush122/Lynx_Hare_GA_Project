# Lynx-Hare Population Dynamics: Genetic Algorithm Optimization

## 📋 Project Overview

This project implements a **Genetic Algorithm (GA)** to estimate the optimal parameters of the **Lotka-Volterra predator-prey model** using historical lynx-hare population data from the Hudson's Bay Company (1845-1935).

The goal is to find the four parameters (α, β, γ, δ) that best fit the observed oscillatory behavior in predator-prey populations using evolutionary computation.

---

## 🎯 Problem Statement

**Objective:** Fit the Lotka-Volterra ODE system to real-world lynx-hare population data using a Genetic Algorithm.

**The Lotka-Volterra Model:**
```
dH/dt = α·H - β·H·L
dL/dt = -γ·L + δ·H·L
```

Where:
- **H** = Hare population (prey)
- **L** = Lynx population (predator)
- **α** = Hare intrinsic growth rate (0.4-1.2)
- **β** = Predation coefficient (0.03-0.12)
- **γ** = Lynx natural mortality rate (0.5-2.0)
- **δ** = Predator efficiency/reproduction (0.005-0.05)

**Challenge:** Find parameter values that minimize prediction error (MAPE < 30%, R² > 0.6)

---

## 🔧 Installation & Setup

### Requirements
```bash
Python 3.7+
numpy
pandas
matplotlib
seaborn
scipy
scikit-learn
```

### Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn
```

### Run the Code
```bash
python lynx_hare_FINAL_optimized.py
```

---

## 📊 Data Source

- **Dataset:** Hudson's Bay Company Lynx-Hare data (1845-1935)
- **Time Period:** 91 years
- **Data Points:** 91 annual records
- **Source:** http://people.whitman.edu/~hundledr/courses/M250F03/LynxHare.txt

---

## 🧬 Genetic Algorithm Details

### Algorithm Structure
1. **Population Initialization:** Random individuals within parameter bounds
2. **Fitness Evaluation:** RMSE between model predictions and observed data
3. **Selection:** Tournament selection (tournament_size=5)
4. **Crossover:** Uniform crossover (probability=0.85)
5. **Mutation:** Gaussian mutation with bounds clipping
6. **Elitism:** Top 10% preserved each generation

### Hyperparameters
| Parameter | Value | Purpose |
|-----------|-------|---------|
| Population Size | 150 | Diverse exploration |
| Generations | 200 | Sufficient convergence |
| Mutation Rate | 0.15 | 15% chance per gene |
| Crossover Rate | 0.85 | 85% recombination rate |
| Elitism Rate | 0.10 | Preserve best 10% |
| Tournament Size | 5 | Selection pressure |

### Parameter Bounds (Optimized)
```python
α (Alpha):     [0.4, 1.2]    # Prey growth rate
β (Beta):      [0.03, 0.12]  # Predation coefficient
γ (Gamma):     [0.5, 2.0]    # Predator mortality
δ (Delta):     [0.005, 0.05] # Predator efficiency
```

---

## 📈 Key Functions

### Fitness Function
```python
def fitness_function(params):
    """Calculates RMSE error between model and observed data"""
    - Validates parameters within bounds
    - Solves Lotka-Volterra ODE system
    - Computes RMSE for both species
    - Returns total error (0.5*hare_RMSE + 0.5*lynx_RMSE)
```

### Performance Metrics
- **RMSE (Root Mean Squared Error):** Prediction accuracy
- **R² (Coefficient of Determination):** Variance explained (target > 0.6)
- **MAPE (Mean Absolute Percentage Error):** Percentage error (target < 30%)

### Visualization Components
1. **GA Convergence Curve:** Best and mean fitness over generations
2. **Parameter Evolution:** Tracking optimal parameters across generations
3. **Hare Model Fit:** Observed vs. predicted hare population
4. **Lynx Model Fit:** Observed vs. predicted lynx population

---

## 🚀 Expected Results

### Typical Output
```
BEST PARAMETERS FOUND
α (Prey growth rate):        0.55-0.65
β (Predation coefficient):   0.05-0.06
γ (Predator mortality):      0.8-1.0
δ (Predator reproduction):   0.01-0.02
RMSE Error:                  3-5

R² (Hare):                   0.65-0.75 ✅
R² (Lynx):                   0.60-0.70 ✅

MAPE (Hare):                 12-18% ✅
MAPE (Lynx):                 10-15% ✅
```

### What Good Performance Looks Like
- ✅ **MAPE < 30%** for both species
- ✅ **R² > 0.6** for both species
- ✅ **Parameters NOT at bounds** (indicates good exploration)
- ✅ **Smooth convergence** in fitness curve

---

## 🐛 Troubleshooting

### Problem: High MAPE (>100%)
**Solution:** Parameter bounds are too wide or too narrow
- Check that parameters are NOT at boundary values
- Adjust bounds if necessary (see Parameter Bounds section)

### Problem: Slow Convergence
**Solution:** Increase population size or generations
```python
ga = GeneticAlgorithm(pop_size=200, generations=250)
```

### Problem: ODE Solver Divergence
**Solution:** Fitness function includes divergence check
- Ensures population stays bounded
- Returns 1e6 error if NaN or extreme values detected

---

## 📁 File Structure

```
lynx_hare_project/
├── lynx_hare_FINAL_optimized.py    # Main script
├── README.md                         # This file
├── SUMMARY.txt                       # Project summary
└── ga_results_final.png              # Output visualization
```

---

## 🔬 Mathematical Background

### Lotka-Volterra Model
The Lotka-Volterra equations describe predator-prey dynamics:

**Prey equation:** dH/dt = αH - βHL
- First term (αH): Exponential growth in absence of predators
- Second term (-βHL): Loss due to predation

**Predator equation:** dL/dt = -γL + δHL
- First term (-γL): Exponential decay without prey
- Second term (δHL): Reproduction from consuming prey

### Why Genetic Algorithm?
- Non-linear, non-convex optimization problem
- Multiple local minima in parameter space
- Traditional gradient methods get stuck
- GA provides global exploration with local refinement

---

## 📚 References

- **Lotka, A. J.** (1925). Elements of Physical Biology. Williams & Wilkins.
- **Volterra, V.** (1926). Variazioni e fluttuazioni del numero d'individui in specie conviventi.
- **Strogatz, S. H.** (2018). Nonlinear Dynamics and Chaos. Westview Press.

---

## 👨‍💻 Author & Development

**Project Type:** Mathematical Biology / Computational Ecology
**Implementation:** Python with NumPy, SciPy, Scikit-learn
**Optimization:** Genetic Algorithm (EA)
**Data:** Hudson's Bay Company Historical Records

---

## 📝 License & Usage

This project is for educational purposes. Use freely for learning and research.

---

## 💡 Future Improvements

1. **Multi-objective GA:** Optimize for both RMSE and parameter realism
2. **Parallel Evaluation:** Use multiprocessing for faster fitness computation
3. **Parameter Uncertainty:** Bayesian approach to estimate confidence intervals
4. **Extension Models:** Include carrying capacity, seasonal effects, age structure
5. **Real-time Visualization:** Live convergence plotting during evolution

---

## ❓ Questions & Support

For issues or questions about this implementation:
1. Check the parameter bounds (most common issue)
2. Verify data loads correctly
3. Ensure all dependencies are installed
4. Review convergence plots for signs of good optimization

---

**Last Updated:** December 6, 2025
**Status:** ✅ Fully Functional
**Version:** 2.0 (Optimized Bounds)
