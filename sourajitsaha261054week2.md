# Black-Scholes Assignment: Written Answers

**Name:** Sourajit Saha (261054)

Write your answers under each question, replacing the *(write here)* line. The coding is in `black_scholes_assignment.ipynb`.

**Guidelines**
- Answer in your own words, 2 to 5 sentences unless the question says otherwise.
- Use actual numbers and plots from your notebook as evidence wherever you can.
- Commit this file and your completed notebook (with outputs saved) to your repository.

---

## Part 1: The pricer

### Q1. Put-call parity
For European options, C − P = S − K·e^(−rT). Why must this hold? Hint: think about what you own if you buy a call and sell a put with the same strike and expiry.

**Your answer:**

Call - put is equal to strike - current strike or else one can buy both and use the better one for risk free reward

---

## Part 2: How price reacts to each input

### Q2. Straight line or curve
In your price-vs-volatility and price-vs-time plots, which curve is close to a straight line and which is curved? What does the time plot tell you about how an option's value decays as expiry approaches?

**Your answer:**

Price vs volatility is straight and the time one is curved, steep near expiry. Value is lost faster when expiry is near.

### Q3. Delta
What does a call delta near 0 mean, and what does a delta near 1 mean? How would you use delta to hedge a position of 100 calls?

**Your answer:**

0 means no change of option price when stock price change 1 means changes almost equal to the stock price. Whatever the delta is, multiply 100 ie number of calls and short that many stocks which will be delta 1

---

## Part 3: Implied volatility and the smile

### Q4. The shape of the smile
Black-Scholes assumes one constant volatility, so implied volatility would plot as a flat line. What shape did you see in your chart instead? Give one reason why traders might pay more for options on one side of the market than the other.

**Your answer:**

Implied volatility is effected by the buyers and sellers of market and represents demand of a stock. if price will rise people will pay more for the higher strike price so they get higher returns in future.

---

## Part 4: Was VIX a fair price for risk?

### Q5. The key question
On average, did VIX overstate or understate the volatility that actually happened? Did selling the straddle earn a premium over the years? Does the worst month change how you feel about the strategy? Quote your average premium, average payoff, win rate and worst month.

**Your answer:**

Overstated, yes, might be very bad if there exists a bad month.

```text
VIX= 16.84, actual is 14.13
average premium (%)               3.894388
average payoff (%)                 3.44403
average pnl (%)                   0.450358
win rate (%)                        65.625
worst month            2020-02-26 00:00:00
worst pnl (%)                   -21.628412
```

### Q6. Shaky assumptions
Name two Black-Scholes assumptions that this experiment shows to be shaky. Point to specific evidence in your plots for each one.

**Your answer:**

Constant volatility: rose a lot at same expiry, uncertain to determine prices.  
Normal distributed log returns, because large movements took place a lot often in data.

---

## Extension (optional)

### Q7. What you tested
If you did an extension (a different strategy, a before-and-after-2021 split, or different strikes), describe what you tested and what you found. Include at least one number from your results.

**Your answer:**

2015 to 2020, 63.38% and 2021 to 2025, 68.42% , performed better in 21 to 25 and avg gain per trade increased from 0.12% to 0.86%.

---

## Final write-up (about one page)

### Q8. Where did Black-Scholes work, and where didn't it?
Draw on your results from Parts 2 to 4. A strong answer uses numbers from your own results and names the specific assumptions that broke.

**Your answer:**

Black Scholes works good in European market predicting the future prices after expiry. Also about delta and hedging what we can do to avoid losses by calculating the effect of stock on calls from delta and protect it by buying opposite. But failed in volatility constant, at same expiry volatility varied a lot from 5 to 10 approximately, diff volatility value needed for all. And daily log returns does follow a normal distribution unusual outliers or bigger gaps comparatively. Average pnl in the last one was 0.45% but the worse loss was about 21% which is a big red flag can wipe capitals. It is good to plan a hedge and calculate sharp move effects, can cause big losses.
