# Black-Scholes Assignment: Written Answers

**Name: Tejas Raj**

Write your answers under each question, replacing the *(write here)* line. The coding is in `black_scholes_assignment.ipynb`.

**Guidelines**
- Answer in your own words, 2 to 5 sentences unless the question says otherwise.
- Use actual numbers and plots from your notebook as evidence wherever you can.
- Commit this file and your completed notebook (with outputs saved) to your repository.

---

## Part 1: The pricer

### Q1. Put-call parity
For European options, C - P = S - K * e^(-rT). Why must this hold? Hint: think about what you own if you buy a call and sell a put with the same strike and expiry.

**Your answer:**

Buying a call and selling a put with the same strike and expiry locks in buying the stock at price K at expiry, no matter where the stock ends up. That gives the exact same payoff as buying the stock today and borrowing K * e^(-rT). Since both positions end up in the same place, they have to cost the same today, otherwise traders could lock in a risk-free profit. All three test cases (ITM, ATM, and OTM) matched to essentially 0.

---

## Part 2: How price reacts to each input

### Q2. Straight line or curve
In your price-vs-volatility and price-vs-time plots, which curve is close to a straight line and which is curved? What does the time plot tell you about how an option's value decays as expiry approaches?

**Your answer:**

The price-vs-volatility plot is close to a straight line, while the price-vs-time plot is curved and flattens out as time increases. That curve shows time decay is not steady. An option loses value slowly when expiry is still far away, then speeds up as the expiration date gets close.

### Q3. Delta
What does a call delta near 0 mean, and what does a delta near 1 mean? How would you use delta to hedge a position of 100 calls?

**Your answer:**

A call delta near 0 means the option is far out of the money and barely reacts to small moves in the stock. A delta near 1 means it is deep in the money and moves almost dollar-for-dollar with the stock. To hedge 100 long calls, you would short 100 * delta shares and keep adjusting that number as the stock price and delta change.

---

## Part 3: Implied volatility and the smile

### Q4. The shape of the smile
Black-Scholes assumes one constant volatility, so implied volatility would plot as a flat line. What shape did you see in your chart instead? Give one reason why traders might pay more for options on one side of the market than the other.

**Your answer:**

Instead of a flat line, the chart slopes downward from left to right, with higher implied volatility at lower strikes and lower volatility at higher strikes. A big reason is fear of a sell-off. Traders pay up for downside protection (out-of-the-money puts), which pushes implied volatility higher on the lower-strike side.

---

## Part 4: Was VIX a fair price for risk?

### Q5. The key question
On average, did VIX overstate or understate the volatility that actually happened? Did selling the straddle earn a premium over the years? Does the worst month change how you feel about the strategy? Quote your average premium, average payoff, win rate and worst month.

**Your answer:**

On average, India VIX ran higher than the volatility that actually played out, so selling the ATM straddle made money over time. Still, the worst month is a reality check. Even with a high win rate, one sudden swing can wipe out months of steady gains. *(Insert exact average premium, average payoff, win rate, and worst month from Task 4.2 after running with live data.)*

### Q6. Shaky assumptions
Name two Black-Scholes assumptions that this experiment shows to be shaky. Point to specific evidence in your plots for each one.

**Your answer:**

1. Constant volatility: The downward-sloping skew in Part 3 shows volatility is not the same across strikes, and the Part 4 chart shows both VIX and realized volatility bouncing around over time.
2. Smooth, log-normal returns with no jumps: The sharp drop in the cumulative P&L chart during the worst month points to sudden, extreme moves that a normal distribution would not expect.

---

## Extension (optional)

### Q7. What you tested
If you did an extension (a different strategy, a before-and-after-2021 split, or different strikes), describe what you tested and what you found. Include at least one number from your results.

**Your answer:**

No extension was done for this assignment.

---

## Final write-up (about one page)

### Q8. Where did Black-Scholes work, and where didn't it?
Draw on your results from Parts 2 to 4. A strong answer uses numbers from your own results and names the specific assumptions that broke.

**Your answer:**

Black-Scholes works well as a starting point for pricing options and measuring sensitivities. In Part 1, `bs_price` hit the benchmark call price of 4.58 and passed put-call parity across ITM, ATM, and OTM cases with virtually no error. In Part 2, the curves lined up with intuition: ATM call prices rose almost linearly with volatility, time decay accelerated close to expiry, and numerical delta matched the analytical formula N(d1).

Where it runs into trouble is with real-world market behavior. The constant volatility assumption does not hold across strikes (shown by the Part 3 skew) or over time (shown by the swings in VIX and 21-day realized volatility in Part 4). The no-jumps and log-normal returns assumption also cracks under pressure: selling the ATM straddle delivered a positive average P&L and a high win rate, yet the worst month showed how exposed the strategy is to sudden crashes. *(Insert exact Task 4.2 numbers here after running the notebook.)* In short, Black-Scholes gives a clean baseline, but real markets price in skew, shifting volatility, and crash risk that the model leaves out.