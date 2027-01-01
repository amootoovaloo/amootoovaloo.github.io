---
layout: post
mathjax: true
title:  "Modelling Daily Temperature for Weather Derivatives"
date:   2026-11-26 08:00:00
author: A.Mootoovaloo
permalink:
categories:
  - Quantitative Finance
  - Machine Learning
excerpt:
description: "A seasonal model of London temperature, its forecasts and the prices of temperature futures."
---

<p align="justify">Many businesses depend on the weather. An energy supplier sells more gas in a cold winter, and a drinks company sells more in a warm summer. Weather derivatives let them protect themselves against this, through contracts whose payoff depends on temperature rather than on the price of anything traded. To price such a contract, we first need a model of how temperature behaves from day to day. In this post, we describe a model we built following the paper <a href="https://doi.org/10.1080/14697680601155334">The volatility of temperature and pricing of weather derivatives</a> by Benth and Šaltytė Benth, fitted to ten years of daily temperature in London. The <a href="https://github.com/amootoovaloo/tempmodel">code</a> is on GitHub.</p>

<!--more-->

<h2>The model</h2>

<p align="justify">The model treats the temperature on day $t$ as a seasonal mean plus a deviation from it:</p>

$$T(t) = s(t) + X(t), \qquad X(t+1) = \alpha\, X(t) + \tilde\sigma(t)\,\epsilon_t, \qquad \epsilon_t \sim N(0, 1).$$

<p align="justify">Each part has a simple interpretation. The seasonal mean $s(t)$ is what we would expect on a typical day at that time of year. The deviation $X(t)$ is how much warmer or colder than usual it is. Each day keeps a fraction $\alpha$ of the previous day's deviation, so an unusually cold spell fades back towards normal, and then a random shock is added. The size of that shock, $\tilde\sigma(t)$, also depends on the time of year. The model is fitted in three steps, one for each of these parts.</p>

<h2>The seasonal mean</h2>

<p align="justify">The seasonal mean is a constant, a linear trend and one sine wave with a period of one year, fitted by least squares. For London, the average level is about 10.8&nbsp;°C and the wave swings about 7&nbsp;°C either side of it, with the coldest days in mid-January and the warmest in late July. A single wave captures the shape of the year remarkably well.</p>

{% include image.html url="/images/blog/temperature-model/seasonal-mean.png" caption="Figure 1. Daily average temperature in London (grey) and the fitted seasonal mean (blue), over ten years." width=800 align="center" %}

<h2>Mean reversion</h2>

<p align="justify">Once the seasonal mean is removed, we regress each day's deviation on the previous day's. This gives $\alpha = 0.77$: a day that is 4&nbsp;°C warmer than usual is followed, on average, by one about 3&nbsp;°C warmer than usual. Deviations therefore halve in roughly two to three days. This is why the weather tomorrow is quite predictable from today, but the weather in a month is not.</p>

<h2>Seasonal volatility</h2>

<p align="justify">The main contribution of the paper is the third step. The size of the daily shocks is not constant through the year. To measure it, we take the squared shocks left over after the second step, average them for each day of the year across the ten years, and fit a smooth curve made of a few sine and cosine waves. In London, the variance is more than twice as large in winter as in late spring and summer. A winter day can be very mild or bitterly cold, depending on where the air comes from, while summer temperatures are more settled.</p>

{% include image.html url="/images/blog/temperature-model/daily-variance.png" caption="Figure 2. Variance of the daily shocks for each day of the year (grey) and the fitted curve (blue). It is highest in December and January." width=700 align="center" %}

<p align="justify">Dividing each shock by its seasonal size leaves residuals that are close to independent and normally distributed, which is what the model assumes. They are not perfect: there is still a little correlation over the first two days. The paper suggests a model with more lags, but for London this improved the one-day forecast by only about 1%, so we kept the simpler version.</p>

<h2>Forecasting</h2>

<p align="justify">With the three parts fitted, the model gives, for any day ahead, a forecast mean and a prediction interval, and it can simulate many possible paths for the year to come. Close to today, the forecast is pulled towards the latest observed temperature. Within a couple of weeks that effect has faded, and the forecast becomes the seasonal mean, with an interval that is wider in winter than in summer.</p>

{% include image.html url="/images/blog/temperature-model/forecast.png" caption="Figure 3. The last six months of data (black), then the forecast mean (blue), 95% prediction interval (shaded) and three simulated paths (grey) for the next year." width=800 align="center" %}

<p align="justify">To check the forecasts honestly, we ran a backtest: from the first day of each of 48 past months, we fitted the model using only earlier data and forecast the following 365 days. Across these 48 forecasts, 93% of days fell inside the 95% interval, slightly fewer than intended because the interval ignores uncertainty in the fitted parameters. The typical error was 1.75&nbsp;°C one day ahead and 2.94&nbsp;°C over the full year, and the forecasts were on average 0.36&nbsp;°C too cold.</p>

<h2>Pricing temperature futures</h2>

<p align="justify">The most widely traded temperature contracts settle on an index built from daily temperatures over a period such as a month. The best known is the heating degree day (HDD) index, which adds up how far each day's temperature falls below 18&nbsp;°C, a natural measure of how much heating is needed. Its counterpart, the cooling degree day (CDD) index, captures the need for cooling on warm days, and other indices simply add up the temperatures themselves.</p>

<p align="justify">This is where the model really pays off. Because it describes the full distribution of temperature on every future day, it turns directly into a fair price for each of these contracts, for any month ahead. The prices follow the seasons just as we would expect: HDD contracts are valuable through the winter and fade away in summer, while CDD contracts come to life in July and August. The seasonal volatility makes the prices more realistic, as it reflects that winter months carry more uncertainty than summer ones. The same framework also prices options on these futures, and it leaves room for a <i>market price of risk</i>, which can be calibrated to market quotes so that the model's prices line up with those observed in the market.</p>

<h2>Room to grow</h2>

<p align="justify">The model also leaves clear directions for further work. The linear trend helps the forecasts by capturing recent warming, and a longer history, ideally several decades, would let it separate genuine climate change more cleanly from year-to-year variation. The data come from weather models, which make it easy to apply the same approach to any location in the world. Since real contracts settle on a named weather station, fitting the model to that station's records is a natural next step. Finally, the framework extends readily, for example with more lags for the short-term dependence or with uncertainty in the fitted parameters included in the prediction interval.</p>

<h2>Closing thoughts</h2>

<p align="justify">What we like about this model is how much it achieves with so little. A sine wave for the seasons, one number for how quickly unusual weather fades, and a smooth curve for how variable the weather is at each time of year are enough to produce calibrated forecasts and a consistent set of prices. The seasonal volatility is the part that is easy to overlook, yet it matters for pricing: the value of protection against an unusually cold winter depends on how unpredictable winter is.</p>
