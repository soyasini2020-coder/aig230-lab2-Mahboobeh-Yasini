# Part 7 – Vocabulary and Frequency Analysis

## Overview
This part teaches you how to:
1. Create a vocabulary (set of unique tokens)
2. Count token frequencies
3. Analyze the most common tokens in the corpus

## Step-by-Step Breakdown

### Step 1: What is Vocabulary?
**Definition:** The vocabulary is the set of unique tokens in a corpus.

**Why it matters:**
- Tells you the linguistic diversity of your text
- Vocabulary size is important for NLP models
- Large vocabulary = more memory/computation needed

### Step 2: Run the Code Cell (Part 7)

The single code cell in Part 7 does three things:

```python
# Create vocabulary as a set of unique tokens
vocabulary = set(filtered_nltk)

# Print vocabulary statistics
print(f"Vocabulary size: {len(vocabulary)}")
print(f"Total tokens: {len(filtered_nltk)}")

# Calculate frequency distribution
freq_dist = Counter(filtered_nltk)

# Show the 10 most common tokens
freq_dist.most_common(10)
```

**What each line does:**

| Code | Purpose |
|------|---------|
| `vocabulary = set(filtered_nltk)` | Create a set (unique tokens only) from the filtered list |
| `len(vocabulary)` | Count unique tokens (vocabulary size) |
| `len(filtered_nltk)` | Count total tokens (including duplicates) |
| `Counter(filtered_nltk)` | Create a frequency counter for all tokens |
| `freq_dist.most_common(10)` | Get the 10 most frequent tokens |

### Step 3: Interpretation

When you run this cell, you'll see:

```
Vocabulary size: 2,234        # Unique tokens
Total tokens: 12,456          # Total tokens (with repetitions)

Most common tokens:
[('said', 456),
 ('would', 378),
 ('country', 245),
 ('people', 234),
 ...]
```

**What this tells you:**
- **Vocabulary size (2,234):** How many different words appear in the corpus
- **Total tokens (12,456):** How many words in total (counting repeats)
- **Ratio (12,456/2,234 ≈ 5.6):** Average word appears ~5.6 times

### Step 4: Key Concepts

**Vocabulary vs. Total Tokens:**
- Vocabulary = unique words (like dictionary entries)
- Total Tokens = all words in text (with duplicates)

**Why count frequencies?**
- Identify important/common concepts
- Detect stop words you might have missed
- Plan for NLP models (rare words vs. common words)

**Zipf's Law:**
In natural language, a few words appear very frequently, while most words appear rarely.
- Top 10 words account for ~20-25% of all tokens
- This is used in NLP for vocabulary selection

## Progression Map

```
Part 1: Raw Text
    ↓
Part 2: Inspect Raw Text
    ↓
Part 3: Word Tokenization
    ↓
Part 4: Sentence Tokenization
    ↓
Part 5: Normalization (lowercase, remove punctuation)
    ↓
Part 6: Stop Word Removal (remove common words)
    ↓
Part 7: Vocabulary & Frequency Analysis ← YOU ARE HERE
    ↓
Part 8: Stemming vs Lemmatization
```

## Code Cell Reference

**Cell ID:** `#VSC-b11f6dd6`

**Location:** Lines 153-159

**What it uses:**
- `filtered_nltk` (output from Part 6)
- `Counter` (already imported from collections)

**What it produces:**
- `vocabulary` (set of unique tokens)
- `freq_dist` (frequency distribution)

## Common Questions

**Q: Why use set() instead of list()?**
A: `set()` automatically removes duplicates, keeping only unique tokens.

**Q: What's the difference between vocabulary and tokens?**
A: Tokens = all words (with repetition). Vocabulary = unique words only.

**Q: How do I get all frequencies, not just top 10?**
A: Use `freq_dist.most_common()` without the number, or access by token: `freq_dist['said']`

**Q: Why is vocabulary size smaller than total tokens?**
A: Because words repeat! Some words appear many times, others only once.

## Next Steps

After Part 7, you move on to:
- **Part 8:** Stemming vs Lemmatization (further word normalization)
- **Part 9:** Byte Pair Encoding (subword tokenization)

