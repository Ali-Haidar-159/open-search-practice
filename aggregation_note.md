# Aggregation : 

## Overview
Aggregation is OpenSearch’s analytics and summary tool. It groups data, summarizes it, and performs calculations—similar to SQL `GROUP BY`, `SUM`, and `AVG`.

## Aggregation Types
There are two main types:

1. **Metric Aggregations**: summarize numeric data (count, sum, avg, min, max, etc.).
2. **Bucket Aggregations**: group documents into buckets/categories; each bucket has a `doc_count`.

---

## Metric Aggregations
Used for numeric/quantitative fields.

### Common metrics
- `avg`: average value of a numeric field.
- `sum`: total of all values.
- `min`: smallest value.
- `max`: largest value.
- `stats`: count, min, max, avg, sum in one response.
- `extended_stats`: stats + variance and standard deviation.
- `value_count`: number of values for a field (not document count).
- `cardinality`: count of unique values (approximate for performance).
- `percentiles`: distribution checkpoints (e.g., 25, 50, 75, 95).
- `percentile_ranks`: for given values, what percentile they fall into.
- `top_hits`: returns top documents from each bucket.
- `geo_bounds`: bounding box for geo data.
- `matrix_stats`: stats + correlation across multiple fields.
- `scripted_metric`: custom aggregation logic via scripts (advanced, can be heavy).

### Example: Average
```json
{
  "aggs": {
    "avg_price": {
      "avg": { "field": "price" }
    }
  }
}
```

### Example: Sum
```json
{
  "aggs": {
    "total_price": {
      "sum": { "field": "price" }
    }
  }
}
```

### Example: Stats
```json
{
  "aggs": {
    "price_stats": {
      "stats": { "field": "price" }
    }
  }
}
```

### Example: Percentiles
```json
{
  "aggs": {
    "price_percentiles": {
      "percentiles": {
        "field": "price",
        "percents": [25, 50, 75, 95]
      }
    }
  }
}
```

### Example: Percentile Ranks
```json
{
  "aggs": {
    "price_ranks": {
      "percentile_ranks": {
        "field": "price",
        "values": [100, 200]
      }
    }
  }
}
```

### Example: Top Hits
```json
{
  "aggs": {
    "top_books": {
      "top_hits": {
        "size": 2,
        "sort": [{ "price": { "order": "desc" } }]
      }
    }
  }
}
```

### Example: Geo Bounds
```json
{
  "aggs": {
    "geo_bounds": {
      "geo_bounds": {
        "field": "location"
      }
    }
  }
}
```

### Example: Matrix Stats
```json
{
  "aggs": {
    "matrix_stats": {
      "matrix_stats": {
        "fields": ["price", "quantity"]
      }
    }
  }
}
```

### Example: Scripted Metric
```json
{
  "aggs": {
    "custom_metric": {
      "scripted_metric": {
        "init_script": "state.total = 0",
        "map_script": "state.total += doc.price.value",
        "combine_script": "return state.total",
        "reduce_script": "double sum = 0; for (s in states) { sum += s } return sum"
      }
    }
  }
}
```

---

## Bucket Aggregations
Bucket aggregations group documents into categories, each with a `doc_count`. They are used for category-wise summaries and analytics.

### Common buckets
- `terms`: group by a field’s exact value (categorical).
- `range`: group numeric values into specified ranges.
- `histogram`: group numeric values into fixed-size intervals.
- `date_histogram`: group by time interval (day, month, year).
- `filter`: one bucket with a single condition.
- `filters`: multiple buckets, each with its own condition.
- `nested`: aggregate inside nested objects.
- `geo_distance`: group by distance ranges from a geo point.

### Example: Terms
```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "books_by_author": {
      "terms": { "field": "author.keyword" }
    }
  }
}
```

### Example: Range
```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 150 },
          { "from": 150, "to": 200 },
          { "from": 200 }
        ]
      }
    }
  }
}
```

### Example: Histogram
```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "price_histogram": {
      "histogram": {
        "field": "price",
        "interval": 50
      }
    }
  }
}
```

Notes on `range` vs `histogram`:
- `range`: you manually define every bucket.
- `histogram`: you provide only the interval; OpenSearch auto-creates buckets without gaps.

### Example: Date Histogram
```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "books_per_year": {
      "date_histogram": {
        "field": "year",
        "calendar_interval": "year"
      }
    }
  }
}
```

### Example: Filter
```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "expensive_books": {
      "filter": { "range": { "price": { "gt": 150 } } }
    }
  }
}
```

### Example: Filters
```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "price_filters": {
      "filters": {
        "filters": {
          "cheap": { "range": { "price": { "lt": 150 } } },
          "expensive": { "range": { "price": { "gte": 150 } } }
        }
      }
    }
  }
}
```

### Example: Nested Aggregation
```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "nested_reviews": {
      "nested": { "path": "reviews" },
      "aggs": {
        "avg_rating": { "avg": { "field": "reviews.rating" } }
      }
    }
  }
}
```

### Example: Geo Distance
```json
GET /users/_search
{
  "size": 0,
  "aggs": {
    "distance_buckets": {
      "geo_distance": {
        "field": "location",
        "origin": "40,-70",
        "ranges": [
          { "to": 100 },
          { "from": 100, "to": 200 },
          { "from": 200 }
        ]
      }
    }
  }
}
```

---

## Nested (Bucket + Metric) Example
Author-wise average price (terms bucket + avg metric):

```json
GET /books/_search
{
  "size": 0,
  "aggs": {
    "books_by_author": {
      "terms": { "field": "author.keyword" },
      "aggs": {
        "avg_price": { "avg": { "field": "price" } }
      }
    }
  }
}
```

---

## Tips & Best Practices
- Use `"size": 0` when you only want aggregation results.
- Use `.keyword` for exact-match fields in `terms` aggregation.
- For large datasets, increase `terms` `size` (default is 10).
- Nested buckets allow multi-level analytics.
- `filter` and `filters` can be more performance-friendly than queries for analytics.
- `date_histogram` is great for time-series summaries.

---
