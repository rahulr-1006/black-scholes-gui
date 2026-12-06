# Black-Scholes Option Pricer

An interactive Streamlit app that prices European call and put options with the Black-Scholes model, computes the main Greeks, and shows how option value moves with spot, volatility, and time.

<img width="1389" height="822" alt="App screenshot" src="https://github.com/user-attachments/assets/21be6a6a-21bd-4b97-9785-65ccdc6f8a57" />

## Features

- **Live pricing.** Sidebar sliders for spot `S`, strike `K`, time to expiry `T` (years), risk-free rate `r`, and volatility `σ`. Call and put prices update as you move them.
- **Greeks.** Delta, Gamma, Vega, and Theta for both the call and the put.
- **Payoff diagram.** Profit/loss at expiration, net of the option premium, for a call or a put (you pick which).
- **Sensitivity charts.** Call and put value as `σ` sweeps from 0.01 to 1.0, and as `T` sweeps from 0.01 to 2 years, with everything else held at the slider values.
- **Price heatmaps.** Call and put prices over a 10x10 grid of spot (80–120) and volatility (0.05–0.75), drawn twice: once as a continuous color map and once as an annotated Seaborn grid with the price in each cell.

## Model

Black-Scholes prices a European option on a non-dividend-paying asset, assuming the asset follows geometric Brownian motion with constant volatility and a constant risk-free rate.

$$
d_1 = \frac{\ln(S/K) + (r + \tfrac{1}{2}\sigma^2)T}{\sigma\sqrt{T}}, \qquad d_2 = d_1 - \sigma\sqrt{T}
$$

$$
C = S\,N(d_1) - K e^{-rT} N(d_2), \qquad P = K e^{-rT} N(-d_2) - S\,N(-d_1)
$$

`N(·)` is the standard normal CDF and `N'(·)` its PDF. The Greeks are the closed-form partial derivatives:

| Greek | Call | Put |
|---|---|---|
| Delta | $N(d_1)$ | $N(d_1) - 1$ |
| Gamma | $\dfrac{N'(d_1)}{S\sigma\sqrt{T}}$ | same as call |
| Vega | $S\,N'(d_1)\sqrt{T}$ | same as call |
| Theta | $-\dfrac{S N'(d_1)\sigma}{2\sqrt{T}} - rKe^{-rT}N(d_2)$ | $-\dfrac{S N'(d_1)\sigma}{2\sqrt{T}} + rKe^{-rT}N(-d_2)$ |

**Units:** Vega is the price change for a 1.00 change in `σ` (divide by 100 for a 1-vol-point change). Theta is the price change per year (divide by 365 for a per-day figure).

**Sanity check:** With `S=42, K=40, T=0.5, r=0.10, σ=0.20`, the pricer gives `C = 4.76` and `P = 0.81`. These match the standard textbook example in Hull's *Options, Futures, and Other Derivatives*, and the two prices satisfy put-call parity.

## Project structure

```
black-scholes-gui/
├── app.py               # Streamlit UI: sliders, prices, Greeks, charts, heatmaps
├── bs_pricing.py        # d1/d2, call/put pricing, and Greeks (math + scipy.stats.norm)
├── black_scholes.ipynb  # Step-by-step calculation of the sanity-check example above
└── requirements.txt
```

## Tech stack

Python, Streamlit, NumPy, SciPy, pandas, Matplotlib, Seaborn.

## Running locally

```bash
git clone https://github.com/rahulr-1006/black-scholes-gui.git
cd black-scholes-gui
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Streamlit opens the app at `http://localhost:8501`.

## Limitations and next steps

- European exercise only, with no dividend yield. American options would need a binomial tree or a finite-difference solver.
- Volatility and rates are flat inputs. There is no implied-volatility solver and no volatility smile or surface.
- Rho is not computed.
- The heatmap grid is fixed at spot 80–120, so it does not re-center when you move the strike far from 100.
- There are no unit tests yet. The obvious first ones would check put-call parity and compare each closed-form Greek against a finite-difference estimate.
