# Black-Scholes Assignment: Written Answers

**Name:**

Write your answers under each question, replacing the *(write here)* line. The coding is in `black_scholes_assignment.ipynb`.

**Guidelines**

- Answer in your own words, 2 to 5 sentences unless the question says otherwise.  
- Use actual numbers and plots from your notebook as evidence wherever you can.  
- Commit this file and your completed notebook (with outputs saved) to your repository.

---

## Part 1: The pricer

### Q1. Put-call parity

For European options, C − P \= S − K·e^(−rT). Why must this hold? Hint: think about what you own if you buy a call and sell a put with the same strike and expiry.

**Your answer:**

*Buying a call and selling a put with the same strike and expiry locks into buying the stock for K at expiration regardless of the price. This matches the payoff of buying the stock today and borrow Ke^(-rT). So, both must cost the same.*

---

## Part 2: How price reacts to each input

### Q2. Straight line or curve

In your price-vs-volatility and price-vs-time plots, which curve is close to a straight line and which is curved? What does the time plot tell you about how an option's value decays as expiry approaches?

**Your answer:**

*Price vs volatility is closer to a straight line and price vs time is curved. As per the plot, option’s value decays faster near expiration.*

### Q3. Delta

What does a call delta near 0 mean, and what does a delta near 1 mean? How would you use delta to hedge a position of 100 calls?

**Your answer:**

*Call delta zero means the price barely moves. Call delta 1 means price moves almost point to point with the index. If call delta is 0.18 then delta of 100 calls is 18, so to balance this I would need to short 18 shares.*

---

## Part 3: Implied volatility and the smile

### Q4. The shape of the smile

Black-Scholes assumes one constant volatility, so implied volatility would plot as a flat line. What shape did you see in your chart instead? Give one reason why traders might pay more for options on one side of the market than the other.

**Your answer:**

*In my chart the line was downward sloped line, in real life it is U shaped or skew. Traders pay for more downside puts because it provides crash protection. Investors put to safeguard themselves from sudden market drops.*

---

## Part 4: Was VIX a fair price for risk?

### Q5. The key question

On average, did VIX overstate or understate the volatility that actually happened? Did selling the straddle earn a premium over the years? Does the worst month change how you feel about the strategy? Quote your average premium, average payoff, win rate and worst month.

**Your answer:**

*On average VIX overstated the volatility that actually happened. Yes, selling the straddle earned a premium over the years. The worst month maybe a one-off experience, it does not change the feeling related to the overall strategy. Average premium: 4.390591087003774. Average payoff:3.5357779841604495, win rate: 0.6906474820143885, worst month: February 2020*

### Q6. Shaky assumptions

Name two Black-Scholes assumptions that this experiment shows to be shaky. Point to specific evidence in your plots for each one.

**Your answer:**

1. *Constant volatility as evident by vix vs realized volatility, there were spikes in February 2020 which constant volatility does not account for.*  
2. Continuous returns without jumps

---

## Extension (optional)

### Q7. What you tested

If you did an extension (a different strategy, a before-and-after-2021 split, or different strikes), describe what you tested and what you found. Include at least one number from your results.

**Your answer:**

*(write here)*

---

## Final write-up (about one page)

### Q8. Where did Black-Scholes work, and where didn't it?

Draw on your results from Parts 2 to 4\. A strong answer uses numbers from your own results and names the specific assumptions that broke.

**Your answer:**

*Black-Scholes worked in calm markets as baseline, and routine delta hedging. But, did not hold up with constant volatility, and returns without jumps.*