---
layout: home
title: Classifying Clothing Products Based on Gender-Specific Advertising Descriptions
list_title: Posts
---

Welcome to our blog! We hope you find our analysis interesting. 

## Overview

Our team trained a model to classify clothing products based on their description as either a "men's" or "women's" product. We specifically selected for items that were shared between categories, excluding any unisex categories, or categories only belonging to one gendered department (for example, "skirts", which often only appears in women's departments). Data was sourced from Banana Republic, J.Crew, Old Navy, Gap, and Calvin Klein. 

In total, we had 2542 data points which we trained with an 80-20 training/test split. Our initial neural network classifier had an 87.4\% test accuracy, our subsequent inference model had a 95.06\% test accuracy and our final inference model on our "cleaned" dataset had a 94.27\% test accuracy. 

We found that certain words and phrases did push our classification to predict product label as 'men' or 'women'. Most were standard and based on general stylistic differences between men's and women's clothing, but some others were more indicative of societal implications of men's and women's fashion.

## Project Motivation

Initially, our project for CIS 5190 was to create a classification model for news articles, to either classify them as belonging to Fox News or NBC. As an extension of this project, we wanted to explore whether the same approach could expose any patterns in a different domain. We decided on retail advertising, specifically on if there were gendered patterns in the way men's and women's clothing was advertised. 

We restricted our dataset to only types of clothing items that were shared by both men's and women's clothing departments, like jeans, tops, and sweaters. We didn't include unisex items, or items that only appeared in one department (for example, "skirts" or "dresses", which often only existed in women's departments). We wanted to see how the same "type" of clothing would match their label of being advertised to 'men' or 'women'. 

## Model and Data Curation

As described in the 'Overview' section, we tried two types of classifiers. First, a neural network (that was very similar to one we'd trained for our initial project). This got 87.4\% accuracy on our test data (we did an 80/20 split across our dataset for training and test data, into 2028 training rows and 506 test rows). 

Next, we attempted a linear inference model, also very closely adapted from the one we used on our initial news classification project. It used a linear SVM and TF-IDF. This had a 95.06\% accuracy on our test data. The linear inference model also made it easier to read which words (or set of words) would push predictions towards one of the labels, "men" or "women". 

Our dataset consisted of product descriptions (taken directly from product pages) and the true label of the product (also scraped directly). After our initial test run, we cleaned our dataset to remove certain types of words: copyrights, trademarks, and licensing information. This actually did have some implications on our test accuracy and findings (see below). 

## Findings

We measured the "mean contribution" of each word and set of words towards a prediction. The more negative values pushed a prediction towards "men" and positive values towards "women". We analyzed the words that had the strongest contributions, and filtered for the words that appeared in at least 20 descriptions (to avoid the 'easier' explanations, where niche descriptions or items would pull a prediction strongly towards a certain label). 

Signals for women's clothing largely had to do with fit and silhouette, like "cropped", "oversized" and "waist". In contrast, men's clothing signals were more about form and function, like "pockets" and "rib". From the test run on our cleaned dataset, here are the top 10 terms pushing towards each label: 

<div style="margin: 1rem 0 1.5rem; padding: 0.8rem 1rem; border: 1px solid #e4e6e7; border-left: 3px solid #687b8a; border-radius: 5px; background: #fafafa;">
  <strong>Terms pushing toward men:</strong>
  <div style="margin-top: 0.35rem; line-height: 1.65;">
      <div style="padding-left: 1rem;">m: -0.1207 (present in 215 descriptions)</div>
      <div style="padding-left: 1rem;">heavyweight: -0.0933 (present in 22 descriptions)</div>
      <div style="padding-left: 1rem;">rib: -0.0915 (present in 188 descriptions)</div>
      <div style="padding-left: 1rem;">spread: -0.0862 (present in 68 descriptions)</div>
      <div style="padding-left: 1rem;">standard: -0.0786 (present in 43 descriptions)</div>
      <div style="padding-left: 1rem;">drawstring: -0.0735 (present in 110 descriptions)</div>
      <div style="padding-left: 1rem;">pockets: -0.0653 (present in 704 descriptions)</div>
      <div style="padding-left: 1rem;">quarter: -0.0640 (present in 34 descriptions)</div>
      <div style="padding-left: 1rem;">pullover: -0.0623 (present in 85 descriptions)</div>
      <div style="padding-left: 1rem;">banded: -0.0596 (present in 39 descriptions)</div>
  </div>
</div>

<div style="margin: 1rem 0 1.5rem; padding: 0.8rem 1rem; border: 1px solid #e4e6e7; border-left: 3px solid #a8755f; border-radius: 5px; background: #fafafa;">
  <strong>Terms pushing toward women:</strong>
  <div style="margin-top: 0.35rem; line-height: 1.65;">
      <div style="padding-left: 1rem;">tie: +0.1383 (present in 23 descriptions)</div>
      <div style="padding-left: 1rem;">wide: +0.1233 (present in 85 descriptions)</div>
      <div style="padding-left: 1rem;">elasticized: +0.1219 (present in 50 descriptions)</div>
      <div style="padding-left: 1rem;">high: +0.1213 (present in 172 descriptions)</div>
      <div style="padding-left: 1rem;">cropped: +0.1078 (present in 80 descriptions)</div>
      <div style="padding-left: 1rem;">length: +0.1075 (present in 194 descriptions)</div>
      <div style="padding-left: 1rem;">oversized: +0.0974 (present in 81 descriptions)</div>
      <div style="padding-left: 1rem;">waist: +0.0861 (present in 365 descriptions)</div>
      <div style="padding-left: 1rem;">waisted: +0.0762 (present in 20 descriptions)</div>
      <div style="padding-left: 1rem;">straps: +0.0755 (present in 21 descriptions)</div>
  </div>
</div>

Here are the top 20 words and two-word phrases pushing towards each label:

<div style="margin: 1rem 0 1.5rem; padding: 0.8rem 1rem; border: 1px solid #e4e6e7; border-left: 3px solid #687b8a; border-radius: 5px; background: #fafafa;">
  <strong>Terms pushing toward men:</strong>
  <div style="margin-top: 0.35rem; line-height: 1.65;">
      <div style="padding-left: 1rem;">trim pullover: -0.1822 (present in 24 descriptions)</div>
      <div style="padding-left: 1rem;">cotton t: -0.1264 (present in 41 descriptions)</div>
      <div style="padding-left: 1rem;">standard fit: -0.1255 (present in 26 descriptions)</div>
      <div style="padding-left: 1rem;">size m: -0.1207 (present in 215 descriptions)</div>
      <div style="padding-left: 1rem;">m: -0.1207 (present in 215 descriptions)</div>
      <div style="padding-left: 1rem;">fit spread: -0.1124 (present in 20 descriptions)</div>
      <div style="padding-left: 1rem;">collar short: -0.1121 (present in 32 descriptions)</div>
      <div style="padding-left: 1rem;">knit collar: -0.0975 (present in 24 descriptions)</div>
      <div style="padding-left: 1rem;">hip pockets: -0.0943 (present in 24 descriptions)</div>
      <div style="padding-left: 1rem;">rib: -0.0915 (present in 188 descriptions)</div>
      <div style="padding-left: 1rem;">spread collar: -0.0878 (present in 66 descriptions)</div>
      <div style="padding-left: 1rem;">spread: -0.0862 (present in 68 descriptions)</div>
      <div style="padding-left: 1rem;">heavyweight: -0.0827 (present in 22 descriptions)</div>
      <div style="padding-left: 1rem;">rib knit: -0.0800 (present in 161 descriptions)</div>
      <div style="padding-left: 1rem;">standard: -0.0786 (present in 43 descriptions)</div>
      <div style="padding-left: 1rem;">drawstring: -0.0735 (present in 110 descriptions)</div>
      <div style="padding-left: 1rem;">fit mid: -0.0729 (present in 35 descriptions)</div>
      <div style="padding-left: 1rem;">pockets back: -0.0712 (present in 127 descriptions)</div>
      <div style="padding-left: 1rem;">pullover style: -0.0672 (present in 41 descriptions)</div>
      <div style="padding-left: 1rem;">monologo at: -0.0663 (present in 25 descriptions)</div>
  </div>
</div>

<div style="margin: 1rem 0 1.5rem; padding: 0.8rem 1rem; border: 1px solid #e4e6e7; border-left: 3px solid #a8755f; border-radius: 5px; background: #fafafa;">
  <strong>Terms pushing toward women:</strong>
  <div style="margin-top: 0.35rem; line-height: 1.65;">
      <div style="padding-left: 1rem;">neck short: +0.1458 (present in 112 descriptions)</div>
      <div style="padding-left: 1rem;">tie: +0.1383 (present in 23 descriptions)</div>
      <div style="padding-left: 1rem;">wide: +0.1233 (present in 85 descriptions)</div>
      <div style="padding-left: 1rem;">elasticized: +0.1219 (present in 50 descriptions)</div>
      <div style="padding-left: 1rem;">high: +0.1213 (present in 172 descriptions)</div>
      <div style="padding-left: 1rem;">cropped: +0.1078 (present in 80 descriptions)</div>
      <div style="padding-left: 1rem;">length: +0.1075 (present in 194 descriptions)</div>
      <div style="padding-left: 1rem;">size s: +0.1067 (present in 244 descriptions)</div>
      <div style="padding-left: 1rem;">shoulder sleeves: +0.1011 (present in 28 descriptions)</div>
      <div style="padding-left: 1rem;">oversized: +0.0974 (present in 81 descriptions)</div>
      <div style="padding-left: 1rem;">drop shoulder: +0.0927 (present in 30 descriptions)</div>
      <div style="padding-left: 1rem;">slightly cropped: +0.0883 (present in 27 descriptions)</div>
      <div style="padding-left: 1rem;">waist: +0.0861 (present in 365 descriptions)</div>
      <div style="padding-left: 1rem;">wide leg: +0.0843 (present in 65 descriptions)</div>
      <div style="padding-left: 1rem;">classic straight: +0.0815 (present in 21 descriptions)</div>
      <div style="padding-left: 1rem;">vented sides: +0.0806 (present in 21 descriptions)</div>
      <div style="padding-left: 1rem;">high rise: +0.0774 (present in 97 descriptions)</div>
      <div style="padding-left: 1rem;">waisted: +0.0762 (present in 20 descriptions)</div>
      <div style="padding-left: 1rem;">straps: +0.0755 (present in 21 descriptions)</div>
      <div style="padding-left: 1rem;">stripes: +0.0736 (present in 33 descriptions)</div>
  </div>
</div>

Another item to note was that "m" and "size m" indicated men's clothing, compared to "size s" indicating women's clothing. This is a bit of a leak, as it's not necessarily a vocabulary signal, but rather that the models for men's clothing are often wearing a size medium, and the models for women's clothing are often wearing a size small. This is reflective of women's fashion often being designed for and modeled on leaner bodies, and men's fashion having a different standard even for models. 

It did not surprise us that women's clothing descriptions spent more words on shape and proportions, while men's descriptions focused more on material and "utility" details of clothing. These patterns do somewhat reflect social norms, that women's clothing focuses more on appearance and men's clothing emphasizes the actual product functionality. 

## Caveats and Limitations 

While our findings were certainly interesting, our data was only sourced from 5 retailers. This is not a true representative of gendered fashion trends or advertising, and we would want to source much more data to broadly generalize. 

We attempted to use scrapers on many other retail websites, but often encountered issues with website bot blockers (oops). While our choice of these retailers was mostly based on the fact that their product descriptions were actually descriptive, part of our consideration had to do with ease of data scraping. If repeating this experiment, we would also want to pick clothing at various different price points, and targeted towards a broader age demographic. 
