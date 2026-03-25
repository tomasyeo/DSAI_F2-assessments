## Mean Squared Error (MSE) Explained

MSE is a fundamental metric that quantifies how far predictions deviate from actual values.

### **Formula**
$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

Where:
- **yᵢ** = actual/observed value
- **ŷᵢ** = predicted value
- **n** = number of observations

### **How It Works**

1. **Calculate residuals**: `(y - ŷ)` for each prediction
2. **Square them**: Eliminates negative values and penalizes large errors more heavily
3. **Average**: Sum divided by n gives mean squared error

### **Example from Your Notebook**

In the diamonds exercise:
- **MSE = 2,372,901**
- This means on average, predictions are off by √2,372,901 ≈ **$1,540**
- The actual prices range widely (from ~$300 to ~$20K), so $1,540 error is reasonable

### **Key Properties**

| Property | Implication |
|----------|------------|
| **Always positive** | Easier to interpret than some metrics |
| **Penalizes large errors** | Squaring means big mistakes hurt more (e.g., error of 10 is 100x worse than error of 1) |
| **Same units as y²** | MSE of 2.37M for price in dollars means error² in dollars² (unintuitive) |
| **Scale-dependent** | Can't compare MSE across datasets with different scales |

### **MSE vs R²**

- **MSE**: Absolute error metric — "how far off are predictions?"
- **R²**: Relative metric — "what % of variance does the model explain?"

In the diamonds example:
- MSE = 2.37M (absolute, hard to interpret alone)
- R² = 0.85 (explains 85% of price variance ✓)

Together they tell the story: The model fits well *and* predictions are reasonably accurate given the data's variance.

`★ Insight ─────────────────────────────────────`
The squaring in MSE is deliberate: it makes the metric very sensitive to outliers. One prediction that's wildly wrong will dominate the average. This is useful for catching systematic failures but problematic if your data has outliers. That's why practitioners often compare MSE with **RMSE** (root mean squared error) or **MAE** (mean absolute error) to understand the true scale of errors.
`─────────────────────────────────────────────────`
