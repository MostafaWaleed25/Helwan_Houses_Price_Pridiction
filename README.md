# Helwan apartment price estimator

How much does the estimated asking price change when an apartment gets 20 m² larger? This project uses multiple linear regression to explore 37 apartment listings in Helwan, Cairo.

## Try it without Python

Download [Helwan_Demo.html](Helwan_Demo.html) and open the saved file in a browser with JavaScript enabled. Move the area slider from 120 to 140 m², leaving 3 bedrooms and 2 bathrooms selected. The estimate rises from EGP 1,605,375 to EGP 1,981,390. Reset returns to the first example.

The orange line uses the selected bedroom and bathroom counts. Teal dots show listings with those counts. Gray dots show other layouts. The demo uses a snapshot of the notebook's fitted parameters and runs offline. Retraining the notebook does not automatically update the HTML.

## Run the notebook

Extract the ZIP. Keep `helwan(1).csv` next to both notebooks. In a terminal in that folder, run

```bash
python -m pip install -r requirements.txt
python -m jupyterlab Helwan_Visual.ipynb
```

Choose **Run → Run All Cells**. Section 9 lets you call `estimate_apartment(area_m2, bedrooms, bathrooms)`. The original file is included as `Helwan_Step_by_Step.ipynb`. The visual edition keeps the original cells and appends sections 7–9.

## How it works

The notebook shuffles the rows with seed 42, trains on 29 and tests on 8. It standardizes area, bedrooms and bathrooms using training statistics, then learns three weights and a bias with 1,000 gradient descent steps at a learning rate of 0.05. The target is the asking price in Egyptian pounds.

![Regression line for three bedrooms and two bathrooms, and distribution of all listing prices](plots/17.png)

## How accurate is it?

| Test metric | EGP |
| --- | ---: |
| Mean absolute error | 366,540 |
| Root mean squared error | 450,235 |

![Predicted versus listed prices and residuals by listing ID](plots/18.png)

On the diagonal the model matches the listing. A negative residual means the estimate was too high. H34 has the largest absolute miss, about EGP 891,000.

These results come from one small split. The CSV includes Dubizzle listing references, not confirmed sale prices. Street, condition and floor are absent from the model. A fitted association, such as a lower estimate for an extra bathroom, cannot establish cause and effect. Use this as a learning project.
