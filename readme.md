# Bilingual E-Commerce Sentiment Analysis

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![spaCy](https://img.shields.io/badge/spaCy-v3.7-green)](#)

## Overview
This project compares English and German Amazon product reviews to discover cultural differences in customer feedback.

**Goal** – Understand what really annoys or delights buyers in each language group.  
**Dataset** – [`amazon_reviews_multi`](https://registry.opendata.aws/amazon-reviews-ml/) (en + de, 400 k reviews)  
**Author** – Dzmitry Lazarchuk · 2025

## Key Findings

### 1. Review Length
- Almost identical:  
  English: 179 chars / 34 words  German: 208 chars / 33 words

### 2. Top Words
| Language | Positive themes                  | Negative themes                     |
|----------|-----------------------------------|-------------------------------------|
| English  | love, great, easy, good           | return, break, order, wait          |
| German   | gut, super, Qualität, Preis, passt| leider, schlecht, kaputt, zurück    |

### 3. Aspect-Based Sentiment (what people complain about most)

| Aspect     | More negative in… | % negative (DE vs EN) |
|------------|-------------------|-----------------------|
| Quality    | German            | 45 % vs 38 %          |
| Service    | German            | 57 % vs 52 %          |
| Fit/Size   | (similar)         | 32 % vs 35 %          |
| Shipping   | English           | 37 % vs 52 %          |
| Price      | English           | 39 % vs 47 %          |

**Takeaway**  
→ German customers care most about material quality and accurate sizing.  
→ English customers get most upset about slow shipping and returns.

## Requirements
```bash
pip install -r requirements.txt