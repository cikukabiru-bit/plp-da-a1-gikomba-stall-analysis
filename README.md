# Gikomba Market Stall Performance Analysis

PLP Academy · Data Analytics with Python · Week 1 assignment
**Author:** Anne Diana Wanjiku Kabiru

## Business problem

Wanjiku runs a fresh-produce stall at Gikomba Market. For two weeks she has written her daily sales in a notebook and kept a rough record of her stock. A page of numbers doesn't tell her whether she's doing well, so she needs the data to answer four questions:

1. **How is my business doing?** What were total and average sales, and which were the best and worst days?
2. **Is it growing?** Did week 2 do better than week 1?
3. **What should I restock?** Which products are at or below their reorder level?
4. **Where should I focus?** Which days and products earn her the most?

## Top three findings

| Question | Finding |
|---|---|
| Is the business growing? | **Yes.** Week 2 sales were KES 24,400 against KES 22,050 in week 1, an increase of **10.7%**. |
| Where should she focus? | **Weekends.** Weekend days average KES 4,900 against KES 2,685 on weekdays, **82.5% higher**. |
| What should she restock? | **Tomatoes** (18 kg, reorder level 25 kg) and **sukuma** (9 kg, reorder level 15 kg). |

## Files

| File | Contents |
|---|---|
| `stall_analysis.ipynb` | The analysis: sales totals and averages, best and worst days, week-on-week growth, restock check and recommendations |

## How to run

**In Google Colab (no installation):** [open the notebook in Colab](https://colab.research.google.com/github/cikukabiru-bit/plp-da-a1-gikomba-stall-analysis/blob/main/stall_analysis.ipynb), then choose **Runtime → Run all**.

**On your own computer:**

```bash
git clone https://github.com/cikukabiru-bit/plp-da-a1-gikomba-stall-analysis.git
cd plp-da-a1-gikomba-stall-analysis
pip install jupyter
jupyter notebook stall_analysis.ipynb
```

Then choose **Kernel → Restart & Run All**.
