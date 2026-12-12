# Transformational AI: Analyzing Ecommerce Large Datasets for Machine Learning

Udacity project (AI Programming with Python, PCEP track). A Jupyter notebook that streams the
[Amazon Reviews 2023](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023) Electronics
data from Hugging Face, cleans it with pandas, exports the highly rated products for a machine
learning team, and visualizes price vs. rating with seaborn and matplotlib.

## What the notebook does

1. **Set up the environment**: checks the Python and Jupyter versions and installs the required packages.
2. **Load the reviews**: streams `raw_review_Electronics` and keeps the first 100 reviews in a DataFrame.
3. **Load the product metadata**: streams `raw_meta_Electronics` (100 items), handles non-numeric prices,
   and adds a product price lookup with exception handling.
4. **Compare the datasets**: uses `.columns`, `.dtypes` and `.info()`. The two datasets are linked by `parent_asin`.
5. **Prepare data for ML**: keeps `title`, `average_rating` and `price`, drops rows with no price or title,
   filters to `average_rating >= 4.5`, and saves the result as CSV and Parquet.
6. **Visualize for the business team**: price histogram, rating vs. price scatterplot, a combined dashboard,
   and a final table of products rated 4.7 or higher.

## Repository contents

| File | Description |
| --- | --- |
| `Udacity - PCEP Project.ipynb` | The project notebook |
| `requirements.txt` | Pinned Python dependencies |
| `top_products.csv` | Cleaned, highly rated products (`title`, `average_rating`, `price`) |
| `top_products.parquet` | The same data in Parquet format |
| `user_inputs.txt` | Answers to the notebook's reflection questions |

## Getting started

Requires Python 3 and an internet connection (the datasets are streamed from Hugging Face).

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook "Udacity - PCEP Project.ipynb"
```

> `datasets` is pinned to `3.0.1` on purpose: version 4 and later no longer runs the Amazon Reviews 2023
> loading script (`trust_remote_code=True`).

Run the cells from top to bottom. The last cells write `top_products.csv`, `top_products.parquet` and
`user_inputs.txt` to the project folder.

## Key findings

- Among the highly rated products, cheaper items are the most frequent, and the frequency drops as price rises.
- Most highly rated products cost between $0 and $200, so a higher price doesn't mean a higher rating.
  One outlier costs more than $800 and is also highly rated.

## Data source

Hou et al., *Bridging Language and Items for Retrieval and Recommendation* (2024), the Amazon Reviews 2023
dataset from McAuley Lab, available on Hugging Face.
