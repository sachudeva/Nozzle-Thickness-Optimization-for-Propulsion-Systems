# Nozzle Thickness Optimization for Bipropellant Propulsion Systems

## Project Overview

This project implements a numerical simulation model for optimizing the nozzle thickness of a bipropellant propulsion system. The code uses analytical methods combined with optimization techniques to determine the optimal nozzle thickness that can withstand operational pressures while minimizing weight.

## Key Features

- **Material Analysis**: Comparison of different high-performance materials (Inconel 718, Stainless Steel 316, Titanium 6Al-4V)
- **Stress Analysis**: Calculation of hoop stress, thermal stress, and bending stress
- **Optimization Algorithm**: Finds the optimal thickness that minimizes weight while maintaining safety margins
- **Sensitivity Analysis**: Examines how design parameters affect the optimal solution
- **Visualization**: Comprehensive plots for results presentation

## Materials Supported

The simulation includes three high-performance materials suitable for rocket nozzle applications:

1. **Inconel 718** (Primary material):
   - Excellent high-temperature strength (up to 980°C)
   - Good creep resistance and oxidation properties
   - High strength-to-weight ratio

2. **Stainless Steel 316**:
   - Cost-effective alternative
   - Good mechanical properties at moderate temperatures

3. **Titanium 6Al-4V**:
   - Excellent strength-to-weight ratio
   - Good corrosion resistance
   - Moderate temperature capability

## Technical Approach

The optimization uses a simplified analytical approach based on thin-walled pressure vessel theory:

1. **Hoop Stress Calculation**: `σ_hoop = (P * D) / (2 * t)`
2. **Thermal Stress Calculation**: Accounts for temperature gradients
3. **Bending Stress Calculation**: From thrust loads
4. **Combined Stress**: Von Mises criterion for multiaxial stress state
5. **Weight Calculation**: Based on geometry and material density
6. **Optimization**: Minimizes weight with constraint of staying below yield strength

## Installation Requirements

```bash
pip install numpy matplotlib scipy pandas
```

## Usage

```python
# Create optimizer with specified material
optimizer = NozzleOptimizer("inconel_718")

# Run optimization
optimal_thickness = optimizer.optimize_thickness()

# Visualize results
optimizer.visualize_results(optimal_thickness)

# Compare materials
material_comparison = optimizer.run_material_comparison()

# Perform sensitivity analysis
sensitivity_results = optimizer.sensitivity_analysis()
```

## Outputs

The simulation generates:
1. Optimal thickness recommendation for the selected material
2. Weight and cost estimates
3. Safety margin calculations
4. Comparative material performance data
5. Sensitivity analysis charts
6. Professional visualizations for presentation

## Application

This tool was developed for de-orbit burn engine design, where optimizing nozzle thickness is critical for:
- Ensuring structural integrity under high pressures and temperatures
- Minimizing weight for launch cost reduction
- Maintaining safety margins for reliable operation
- Comparing material options for performance and cost

## Future Enhancements

Potential improvements include:
- Integration with finite element analysis (FEA) packages
- More detailed thermal modeling
- Fatigue analysis for multiple burn cycles
- Creep analysis for prolonged operations
- Additional material options

## Author

Developed as part of a propulsion system design internship focusing on numerical simulation and optimization techniques for aerospace applications.
