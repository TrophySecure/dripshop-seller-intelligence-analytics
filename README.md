[Dripshop Seller Intelligence Analytics](https://apify.com/scraper-tools/dripshop-seller-intelligence-analytics?fpr=data)

# Dripshop Seller Intelligence

Analyse Dripshop sellers and extract structured intelligence including reputation, activity, reviews, and box break analytics.

This Actor collects seller data and calculates advanced seller metrics useful for marketplace research, competitor monitoring, and reseller analytics.

---

# Features

## Seller Profile Data

Extracts structured seller information including:

- Seller ID
- Seller slug
- Seller name
- Seller followers
- Seller lifetime sales
- Seller rating
- Seller stream count
- Seller description
- Seller location and store type

---

## Review Analytics

Calculates seller reputation metrics including:

- Review count
- Reviews analysed
- Average review rating
- Positive review ratio
- Negative review ratio

---

## Box Break Analytics

Analyses current active box breaks including:

- Active break count
- Average break price
- Sell-through rate
- Inventory utilisation

---

## Advanced Computed Metrics

The actor calculates seller intelligence metrics such as:

- Seller activity score
- Seller reputation score
- Seller tier classification
- Seller demand score
- Seller growth score
- Estimated monthly break revenue
- Estimated platform commission
- Estimated platform fees
- Estimated monthly profit estimate

These metrics help identify high-performing sellers and potential marketplace opportunities.

---

# Input

Example input:

```
{
  "sellers": ["Rockets_Revenge"],
  "includeReviews": true,
  "maxReviewsPerSeller": 50,
  "includeBoxBreaks": true
}
```

## Parameters

| Field | Type | Description |
| --- | --- | --- |
| sellers | array | List of Dripshop seller slugs |
| includeReviews | boolean | Fetch seller reviews |
| maxReviewsPerSeller | integer | Maximum number of reviews to analyse |
| includeBoxBreaks | boolean | Fetch active box breaks |

---

# Example Output

```
{
  "sellerSlug": "Rockets_Revenge",
  "sellerFollowers": 1599,
  "sellerLifetimeSales": 28450,
  "sellerRating": 4.9,
  "sellerActivityScore": 51,
  "sellerReputationScore": 61,
  "sellerTier": "Bronze"
}
```

Results include both raw seller data and computed marketplace intelligence metrics.

---

# Use Cases

### Marketplace Intelligence

Track seller activity and identify top-performing sellers.

### Reseller Research

Discover profitable sellers and high-demand streams.

### Competitor Monitoring

Analyse seller growth, reputation trends, and engagement.

### Automated Data Pipelines

Export data into analytics tools or data warehouses.

---

# Running the Actor

## Apify Console

1. Open the Actor
2. Click **Run**
3. Enter seller slugs
4. Download results from the dataset

Results can be exported in:

- JSON
- CSV
- Excel
- XML

---

## API Example

Run the actor:

POST [https://api.apify.com/v2/acts/YOUR_ACTOR_ID/runs](https://api.apify.com/v2/acts/YOUR_ACTOR_ID/runs)

Fetch results:

GET [https://api.apify.com/v2/datasets/DATASET_ID/items](https://api.apify.com/v2/datasets/DATASET_ID/items)

---

# Limits

Default safe limits:

- Max sellers per run: 50
- Max reviews per seller: 100
- Box breaks per seller: 10

These limits help prevent excessive API load.

---

# Roadmap

Planned improvements:

- Incremental monitoring
- Historical seller analytics
- Proxy support
- Scheduling examples
- Webhook integrations
- Seller comparison analytics

---

# Disclaimer

This Actor is an independent data extraction tool and is not affiliated with Dripshop.