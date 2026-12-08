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

<div class="term-panels">
  <section class="term-panel term-panel--men" aria-labelledby="top-10-men">
    <h3 id="top-10-men">Top 10 · Toward men</h3>
    <ol class="term-list">
      <li class="term-item" style="--bar-width: 100%"><span class="term-rank">01</span><span class="term-name">m</span><span class="term-metrics"><span class="term-score">−0.1207</span><span class="term-count">215 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 77.3%"><span class="term-rank">02</span><span class="term-name">heavyweight</span><span class="term-metrics"><span class="term-score">−0.0933</span><span class="term-count">22 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 75.9%"><span class="term-rank">03</span><span class="term-name">rib</span><span class="term-metrics"><span class="term-score">−0.0915</span><span class="term-count">188 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 71.4%"><span class="term-rank">04</span><span class="term-name">spread</span><span class="term-metrics"><span class="term-score">−0.0862</span><span class="term-count">68 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 65.1%"><span class="term-rank">05</span><span class="term-name">standard</span><span class="term-metrics"><span class="term-score">−0.0786</span><span class="term-count">43 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 60.9%"><span class="term-rank">06</span><span class="term-name">drawstring</span><span class="term-metrics"><span class="term-score">−0.0735</span><span class="term-count">110 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 54.1%"><span class="term-rank">07</span><span class="term-name">pockets</span><span class="term-metrics"><span class="term-score">−0.0653</span><span class="term-count">704 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 53%"><span class="term-rank">08</span><span class="term-name">quarter</span><span class="term-metrics"><span class="term-score">−0.0640</span><span class="term-count">34 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 51.6%"><span class="term-rank">09</span><span class="term-name">pullover</span><span class="term-metrics"><span class="term-score">−0.0623</span><span class="term-count">85 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 49.4%"><span class="term-rank">10</span><span class="term-name">banded</span><span class="term-metrics"><span class="term-score">−0.0596</span><span class="term-count">39 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
    </ol>
  </section>

  <section class="term-panel term-panel--women" aria-labelledby="top-10-women">
    <h3 id="top-10-women">Top 10 · Toward women</h3>
    <ol class="term-list">
      <li class="term-item" style="--bar-width: 100%"><span class="term-rank">01</span><span class="term-name">tie</span><span class="term-metrics"><span class="term-score">+0.1383</span><span class="term-count">23 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 89%"><span class="term-rank">02</span><span class="term-name">wide</span><span class="term-metrics"><span class="term-score">+0.1233</span><span class="term-count">85 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 88.1%"><span class="term-rank">03</span><span class="term-name">elasticized</span><span class="term-metrics"><span class="term-score">+0.1219</span><span class="term-count">50 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 87.7%"><span class="term-rank">04</span><span class="term-name">high</span><span class="term-metrics"><span class="term-score">+0.1213</span><span class="term-count">172 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 77.9%"><span class="term-rank">05</span><span class="term-name">cropped</span><span class="term-metrics"><span class="term-score">+0.1078</span><span class="term-count">80 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 77.7%"><span class="term-rank">06</span><span class="term-name">length</span><span class="term-metrics"><span class="term-score">+0.1075</span><span class="term-count">194 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 70.1%"><span class="term-rank">07</span><span class="term-name">oversized</span><span class="term-metrics"><span class="term-score">+0.0974</span><span class="term-count">81 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 62.3%"><span class="term-rank">08</span><span class="term-name">waist</span><span class="term-metrics"><span class="term-score">+0.0861</span><span class="term-count">365 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 55%"><span class="term-rank">09</span><span class="term-name">waisted</span><span class="term-metrics"><span class="term-score">+0.0762</span><span class="term-count">20 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 54.6%"><span class="term-rank">10</span><span class="term-name">straps</span><span class="term-metrics"><span class="term-score">+0.0755</span><span class="term-count">21 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
    </ol>
  </section>
</div>

Here are the top 20 words and two-word phrases pushing towards each label:

<div class="term-panels">
  <section class="term-panel term-panel--men" aria-labelledby="top-20-men">
    <h3 id="top-20-men">Top 20 · Toward men</h3>
    <ol class="term-list">
      <li class="term-item" style="--bar-width: 100%"><span class="term-rank">01</span><span class="term-name">trim pullover</span><span class="term-metrics"><span class="term-score">−0.1822</span><span class="term-count">24 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 69.2%"><span class="term-rank">02</span><span class="term-name">cotton t</span><span class="term-metrics"><span class="term-score">−0.1264</span><span class="term-count">41 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 68.9%"><span class="term-rank">03</span><span class="term-name">standard fit</span><span class="term-metrics"><span class="term-score">−0.1255</span><span class="term-count">26 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 66.2%"><span class="term-rank">04</span><span class="term-name">size m</span><span class="term-metrics"><span class="term-score">−0.1207</span><span class="term-count">215 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 66.2%"><span class="term-rank">05</span><span class="term-name">m</span><span class="term-metrics"><span class="term-score">−0.1207</span><span class="term-count">215 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 61.7%"><span class="term-rank">06</span><span class="term-name">fit spread</span><span class="term-metrics"><span class="term-score">−0.1124</span><span class="term-count">20 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 61.5%"><span class="term-rank">07</span><span class="term-name">collar short</span><span class="term-metrics"><span class="term-score">−0.1121</span><span class="term-count">32 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 53.3%"><span class="term-rank">08</span><span class="term-name">knit collar</span><span class="term-metrics"><span class="term-score">−0.0975</span><span class="term-count">24 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 51.6%"><span class="term-rank">09</span><span class="term-name">hip pockets</span><span class="term-metrics"><span class="term-score">−0.0943</span><span class="term-count">24 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 50.2%"><span class="term-rank">10</span><span class="term-name">rib</span><span class="term-metrics"><span class="term-score">−0.0915</span><span class="term-count">188 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 48.2%"><span class="term-rank">11</span><span class="term-name">spread collar</span><span class="term-metrics"><span class="term-score">−0.0878</span><span class="term-count">66 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 47.3%"><span class="term-rank">12</span><span class="term-name">spread</span><span class="term-metrics"><span class="term-score">−0.0862</span><span class="term-count">68 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 45.3%"><span class="term-rank">13</span><span class="term-name">heavyweight</span><span class="term-metrics"><span class="term-score">−0.0827</span><span class="term-count">22 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 43.9%"><span class="term-rank">14</span><span class="term-name">rib knit</span><span class="term-metrics"><span class="term-score">−0.0800</span><span class="term-count">161 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 43.1%"><span class="term-rank">15</span><span class="term-name">standard</span><span class="term-metrics"><span class="term-score">−0.0786</span><span class="term-count">43 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 40.3%"><span class="term-rank">16</span><span class="term-name">drawstring</span><span class="term-metrics"><span class="term-score">−0.0735</span><span class="term-count">110 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 40%"><span class="term-rank">17</span><span class="term-name">fit mid</span><span class="term-metrics"><span class="term-score">−0.0729</span><span class="term-count">35 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 39.1%"><span class="term-rank">18</span><span class="term-name">pockets back</span><span class="term-metrics"><span class="term-score">−0.0712</span><span class="term-count">127 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 36.8%"><span class="term-rank">19</span><span class="term-name">pullover style</span><span class="term-metrics"><span class="term-score">−0.0672</span><span class="term-count">41 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 36.4%"><span class="term-rank">20</span><span class="term-name">monologo at</span><span class="term-metrics"><span class="term-score">−0.0663</span><span class="term-count">25 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
    </ol>
  </section>

  <section class="term-panel term-panel--women" aria-labelledby="top-20-women">
    <h3 id="top-20-women">Top 20 · Toward women</h3>
    <ol class="term-list">
      <li class="term-item" style="--bar-width: 100%"><span class="term-rank">01</span><span class="term-name">neck short</span><span class="term-metrics"><span class="term-score">+0.1458</span><span class="term-count">112 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 94.9%"><span class="term-rank">02</span><span class="term-name">tie</span><span class="term-metrics"><span class="term-score">+0.1383</span><span class="term-count">23 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 84.6%"><span class="term-rank">03</span><span class="term-name">wide</span><span class="term-metrics"><span class="term-score">+0.1233</span><span class="term-count">85 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 83.6%"><span class="term-rank">04</span><span class="term-name">elasticized</span><span class="term-metrics"><span class="term-score">+0.1219</span><span class="term-count">50 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 83.2%"><span class="term-rank">05</span><span class="term-name">high</span><span class="term-metrics"><span class="term-score">+0.1213</span><span class="term-count">172 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 73.9%"><span class="term-rank">06</span><span class="term-name">cropped</span><span class="term-metrics"><span class="term-score">+0.1078</span><span class="term-count">80 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 73.7%"><span class="term-rank">07</span><span class="term-name">length</span><span class="term-metrics"><span class="term-score">+0.1075</span><span class="term-count">194 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 73.2%"><span class="term-rank">08</span><span class="term-name">size s</span><span class="term-metrics"><span class="term-score">+0.1067</span><span class="term-count">244 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 69.3%"><span class="term-rank">09</span><span class="term-name">shoulder sleeves</span><span class="term-metrics"><span class="term-score">+0.1011</span><span class="term-count">28 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 67%"><span class="term-rank">10</span><span class="term-name">oversized</span><span class="term-metrics"><span class="term-score">+0.0974</span><span class="term-count">81 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 63.1%"><span class="term-rank">11</span><span class="term-name">drop shoulder</span><span class="term-metrics"><span class="term-score">+0.0927</span><span class="term-count">30 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 60.6%"><span class="term-rank">12</span><span class="term-name">slightly cropped</span><span class="term-metrics"><span class="term-score">+0.0883</span><span class="term-count">27 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 59.1%"><span class="term-rank">13</span><span class="term-name">waist</span><span class="term-metrics"><span class="term-score">+0.0861</span><span class="term-count">365 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 57.8%"><span class="term-rank">14</span><span class="term-name">wide leg</span><span class="term-metrics"><span class="term-score">+0.0843</span><span class="term-count">65 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 55.6%"><span class="term-rank">15</span><span class="term-name">classic straight</span><span class="term-metrics"><span class="term-score">+0.0815</span><span class="term-count">21 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 55.3%"><span class="term-rank">16</span><span class="term-name">vented sides</span><span class="term-metrics"><span class="term-score">+0.0806</span><span class="term-count">21 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 53%"><span class="term-rank">17</span><span class="term-name">high rise</span><span class="term-metrics"><span class="term-score">+0.0774</span><span class="term-count">97 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 52.3%"><span class="term-rank">18</span><span class="term-name">waisted</span><span class="term-metrics"><span class="term-score">+0.0762</span><span class="term-count">20 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 51.8%"><span class="term-rank">19</span><span class="term-name">straps</span><span class="term-metrics"><span class="term-score">+0.0755</span><span class="term-count">21 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
      <li class="term-item" style="--bar-width: 50.5%"><span class="term-rank">20</span><span class="term-name">stripes</span><span class="term-metrics"><span class="term-score">+0.0736</span><span class="term-count">33 descriptions</span></span><span class="term-bar" aria-hidden="true"><span></span></span></li>
    </ol>
  </section>
</div>

Another item to note was that "m" and "size m" indicated men's clothing, compared to "size s" indicating women's clothing. This is a bit of a leak, as it's not necessarily a vocabulary signal, but rather that the models for men's clothing are often wearing a size medium, and the models for women's clothing are often wearing a size small. This is reflective of women's fashion often being designed for and modeled on leaner bodies, and men's fashion having a different standard even for models. 

It did not surprise us that women's clothing descriptions spent more words on shape and proportions, while men's descriptions focused more on material and "utility" details of clothing. These patterns do somewhat reflect social norms, that women's clothing focuses more on appearance and men's clothing emphasizes the actual product functionality. 

## Caveats and Limitations 

While our findings were certainly interesting, our data was only sourced from 5 retailers. This is not a true representative of gendered fashion trends or advertising, and we would want to source much more data to broadly generalize. 

We attempted to use scrapers on many other retail websites, but often encountered issues with website bot blockers (oops). While our choice of these retailers was mostly based on the fact that their product descriptions were actually descriptive, part of our consideration had to do with ease of data scraping. If repeating this experiment, we would also want to pick clothing at various different price points, and targeted towards a broader age demographic. 
