# Brownian_motion Plan:
## Quant Foundations
A small learning project for building intuition about probability distributions and Brownian motion through simulation. It is *not* a pricing model, a trading strategy or a forecasting tool.

I'd describe this project as: a simulation study that checks core results of probability theory numerically. Sample moments of Normal, Uniform and Exponential draws converge to theory at roughly the 1/√n rate, with the heavy-tailed Exponential converging most slowly. A vectorised Brownian motion simulation reproduces Var(W_t) = t and uncorrelated increments across 10,000 paths. Its main limitations are the reliance on one seed and informal checks. The natural next step is geometric Brownian motion and Monte Carlo option pricing checked against Black–Scholes.

## What is simulated:
notebooks/distributions_brownian_motion.ipynb
- Normal(0,1), Uniform (0,1), Exponential(rate 1): 10,000 draws each. For each one: a density-normalised histogram with theoretical pdf (written in NumPy) on top, sample vs theoretical mean and variance, and a pandas summary table.
- Standard Brownian motion on [0,1]: 5 paths with 500 steps, built from increments $sqrt(dt)*Z$ with $W(0) = 0$. A check over 10,000 paths confirms that $Var(W(t)) ≈ t$.

All randomness uses $np.random.default_rng(42)$, so results can be reproduced. Every step comes with Markdown explaining both the code and the maths.

## How to run:
pip install -r requirements.txt
jupyter notebook notebooks/distributions_brownian_motion.ipynb

Tools: Python 3, NumPy, pandas, Matplotlib

## Limitations:
- Brownian motion here is standard (no drift, unit variance rate). No asset prices, returns or option values are modelled, and nothing is calibrated to mark data.
- Simulated paths are random draws from an idealised model, not predictions. Real returns show fat tails, volatility clustering and jumps, which are not captured here.


# Brownian_motion Review:
## 1. What the project set out to do
The aim was to build intuition for two foundations of quantitative finance through code. The first is how samples from common distributions behave compared with theory. The second is how Brownian motion is built and why its properties hold. It was deliberately limited to the maths: Section E says outright that there's no drift, no price modelling, no prediction and no calibration.

## 2. What was done and what came out
The first half draws 10,000 observations each from Normal(0,1), Uniform(0,1) and Exponential(rate 1). It compares sample means and variances with the theoretical values and overlays the true pdf on each histogram. The pdfs are written in NumPy rather than taken from SciPy, which keeps the maths visible.

| Distribution | Sample Mean | Theoretical Mean | Sample Variance | Theoretical Variance |
| - | - | - | - | - |
| Normal(0,1) | -0.0102 | 0 | 1.0127 | 1 |
| Uniform(0,1) | 0.5036 | 0.5 | 0.0834 | 0.0833 |
| Exponential(1) | 1.0100 | 1 | 1.0556 | 1 |

All three are close. The Exponential variance is the biggest gap, about two standard errors away, and the notebook puts this down to the long right tail. A few large draws can move the sample variance a lot.

The second half simulates 5 Brownian paths with 500 steps each, using increments $√dt·Z$ and showing a $±2√t$ envelope. A 10,000-path experiment then checks the theory numerically:
| Time (t) | Theoretical Var($W_t$) | Simulated Var($W_t$) |
| - | - | - |
| 0.25 | 0.25 | 0.2478 |
| 0.50 | 0.50 | 0.4983 |
| 0.75 | 0.75 | 0.7439 |
| 1.00 | 1.00 | 0.9925 |
The correlation between increments over [0.25, 0.5] and [0.75, 1] came out at −0.0031, which is effectively zero. That fits independent increments.

## 3. What worked well
The structure of theory, then simulation, then comparison is the right habit for quant work, because it makes a wrong implementation visible. The code is vectorised (whole arrays of paths built with `cumsum` instead of Python loops), so the 10,000-path check runs quickly. Using `np.random.default_rng(42)` makes the results reproducible. Two pitfalls are handled explicitly: NumPy's exponential takes the scale 1/λ rather than the rate, and the expected sampling error is about $1/√n$. The notebook also says plainly what the model does not do, which is a sign of maturity in a portfolio project.

## 4. Limitations
The honest weaknesses are worth knowing, because an interviewer may raise them.

 **Single seed.** Every number comes from one random draw. A small discrepancy, like the Exponential variance, could be bad luck or something systematic, and one run can't tell you which. Repeating over many seeds, or reporting confidence intervals, would settle it.

**Informal checks.** "Looks close" and "histogram matches the curve" aren't statistical tests. The obvious upgrades are Q-Q plots, Kolmogorov–Smirnov or chi-square tests, and confidence intervals for the mean and variance.

**Independence via correlation.** Zero correlation doesn't imply independence in general. It does here, but only because Brownian increments are jointly Gaussian. The notebook relies on that implicitly, and stating it explicitly would make the argument tighter.

**Discretisation.** The paths are random walks on a grid of 500 points that approximate a continuous process. That's fine for these checks, but properties like quadratic variation or path roughness depend on step size, and those weren't explored.

**No drift and no prices.** Standard Brownian motion has mean zero and can go negative, so it isn't a model of asset prices yet. The step to geometric Brownian motion is where the finance begins.

## Overall Views/Takes of the Project
As mentioned within the notebook, this is a simulation to check my understanding of the content, not a practical pricing model.
The value isn't in getting 0.9925 ≈ 1, it's that if the code had used dt instead of √dt for the increment scale, the variance check would have caught it straight away.

%#---------------------------


Since the convergence speed depends on the distribution, not just n, the standard error of the sample variance depends on the fourth moment ($μ_4 = E[(X-μ)]^4$). Which is why the Exponential, with its heavy right tail, was the noisiest result. You could argue this is a small-scale version of why fat-tailed financial returns make risk estimates unstable.

Brownian motion and Black-Scholes assume Gaussian log-returns, but real returns show fat tails and volatility clustering. Thus the Normal is a convenient assumption, not a fact about markets, this project is valuable precisely because it makes the idealised baseline clear, so departures from it in real data become measurable.

√t scaling is the most important idea in the project. The ±2√t band and the variance table both come from Var(W_t) = t. That one fact explains why volatility is quoted annualised and scaled by √time, and why uncertainty grows more slowly than linearly with horizon.

By writing paths as a cumulative sum of an increment matrix makes the maths (a sum of independent increments) and the code look the same. The vectorisation is a modelling skill not just a speed trick. You could argue that thinking in arrays makes Monte Carlo code both faster and easier to check.

The simulation confirms textbook results without testing anything uncertain. It's legitimate to say the project is mainly a well-executed exercise, and that the interesting work starts when you apply the same machinery to something whose answer you don't already know.

%#---------------------------



## 6. Ideas for - What I'd do next
**Strengthen the statistics.** 
- Add Q-Q plots for each distribution, which are the straight-line diagnostic that came up earlier in place of regression. 
- Add a convergence plot of absolute error against n on log-log axes, which should show a slope of about −1/2. 
- Add confidence intervals and a KS test. Repeat the variance check over, say, 100 seeds and plot how the estimates are spread.

**Go deeper into Brownian motion.** 
- Check quadratic variation (the sum of squared increments over [0, T] → T as dt → 0) at several step sizes. 
- Check the scaling property $W_{ct} ~ √c·W_t$. 
- Simulate the distribution of the running maximum and compare it with the reflection-principle result.

**Move to finance with geometric Brownian motion.** 
- Simulate $S_t = S_0·exp((μ − σ²/2)t + σW_t)$. Show that $E[S_T] = S_0e^{μT}$ while the median is $S_0e^{(μ − σ²/2)T}$. That gap is the Itô correction, and seeing it in simulation is a strong interview talking point.

**Price an option, which is the next step on your roadmap.** 
- Price a European call by Monte Carlo under risk-neutral GBM.
- Compare it with the Black–Scholes closed form and plot the pricing error with its 95% confidence band against the number of paths. Then build a binomial tree and show it converges to the same price as the number of steps increases.
- Variance reduction (antithetic variates, control variates) is a natural extension.

**Test it against reality.** 
- Download daily prices for an index, compute log-returns, and compare them with a fitted Normal using a Q-Q plot, kurtosis and tail frequencies. That directly tests the assumption the project relies on.

**Engineering polish.** 
- Move the simulation functions into a small .py module with unit tests (e.g. asserting that the simulated variance falls within a tolerance of t).
- Embed the key plots in the README so a recruiter can see results without running anything.

## Development Notes
I designed the project scope and plan, and used an AI coding assistant to help write the initial implementation. I then reviewed every part of the code and the maths, checked the results against theory, and annotated the notebook with my own explanatory comments.
