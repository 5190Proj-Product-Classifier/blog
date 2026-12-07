---
layout: home
title: Classifying Clothing Products Based on Gender-Specific Advertising Descriptions
list_title: Posts
---

Welcome to my blog. This is where I’ll share notes, ideas, and things I’m learning.

## Overview

Our team trained a model to classify clothing products based on their description as either a "men's" or "women's" product. We specifically selected for items that were shared between categories, excluding any unisex categories, or categories only belonging to one gendered department (for example, "skirts", which often only appears in women's departments). Data was sourced from Banana Republic, J.Crew, Old Navy, Gap, and Calvin Klein. 

In total, we had 2542 data points which we trained with an 80-20 training/test split. Our initial neural network classifier had an 87.4\% test accuracy, our subsequent inference model had a 95.06\% test accuracy and our final inference model on our "cleaned" dataset had a 94.27\% test accuracy. 

We found that certain words and phrases did push our classification to predict product label as 'men' or 'women'. Most were standard and based on general stylistic differences between men's and women's clothing, but some others were more indicative of societal implications of men's and women's fashion.

## Project Motivation

Initially, our project for CIS 5190 was to create a classification model for news articles, to either classify them as belonging to Fox News or NBC. As an extension of this project, we wanted to explore whether the same approach could expose any patterns in a different domain. We decided on retail advertising, specifically on if there were gendered patterns in the way men's and women's clothing was advertised. 

We restricted our dataset to only types of clothing items that were shared by both men's and women's clothing departments, like jeans, tops, and sweaters. We didn't include unisex items, or items that only appeared in one department (for example, "skirts" or "dresses", which often only existed in women's departments). We wanted to see how the same "type" of clothing would match their label of being advertised to 'men' or 'women'. 

## Model

## Findings
