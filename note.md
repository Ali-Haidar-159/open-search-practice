###  1.Create a table/index :
```sql
CREATE TABLE products(
  id INT PRIMARY KEY,
  name VARCHAR(50),
  price INT,
  category VARCHAR(30)
);
```

```json
PUT products
{
  "mappings": {
    "properties": {
      "id": {"type": "integer"},
      "name": {"type": "text"},
      "price": {"type": "integer"},
      "category": {"type": "keyword"}
    }
  }
}
```


### 2.Insert data into a table/index :
```sql
INSERT INTO products VALUES (1,'iPhone 15',1200,'mobile');
INSERT INTO products VALUES (2,'Samsung Galaxy',900,'mobile');
INSERT INTO products VALUES (3,'MacBook Pro',2500,'laptop');
```

```json
POST products/_doc
{
 "id":1,
 "name":"iPhone 15",
 "price":1200,
 "category":"mobile"
}

POST products/_doc
{
 "id":2,
 "name":"Samsung Galaxy",
 "price":900,
 "category":"mobile"
}

POST products/_doc
{
 "id":3,
 "name":"MacBook Pro",
 "price":2500,
 "category":"laptop"
}
```


### 3.Print all data from a table/index :
```sql
SELECT * FROM products;
```

```json
GET products/_search
{
 "query":{
   "match_all":{}
 }
}
```

### 4.Print a specifiq from a table/index :
```sql
SELECT name, price FROM products;
```

```json
GET products/_search
{
 "_source": ["name", "price"],  // we have to say which field i want to print
 "query": {
   "match_all": {} // means all document , no filter added
 }
} // print name, price of all document
```


### 5.Filter data from a table/index using a condtion :
```sql
SELECT * FROM products WHERE id=1 ;

SELECT * FROM products WHERE price > 100 AND price<=200 ;
```

```json
GET products/_search
{
  "query": {
    "match": { //match is used for filtering data . it returns exact+relevent data
      "id": 1
    }
  }
}

GET products/_search
{
  "query": {
    "range": { 
      "price": {
        "gte": 100,
        "lte": 200
      }
    } // returns those data whose price 100-200
  }
}
```


### 6.If we want to add multiple condition then we have to use bool query :
```sql
SELECT * FROM products 
WHERE price > 100 AND category = 'Fashion';
```

```json
GET products/_search
{
  "query": {
    "bool": { // returns true or false 
      "must": [
        {
          "match": {
            "category": "Fashion"
          }
        } ,
        {
          "range": {
            "price": {
              "gte": 100
            }
          }
        }
      ]
    }
  }
}
```
```
must --> is a Array of condtions (AND operation)
must not --> is a Array of condtions (NOT operation)
should --> is a Array of condtions (OR operation)
```
| Query Type   | Use Case                 | Analyzer | SQL Equivalent                       |
|-------------|--------------------------|---------|-------------------------------------|
| `match_all` | all  document              | N/A     | `SELECT * FROM table`               |
| `match`     | Full-text search         | Yes     | `WHERE column LIKE '%value%'`       |
| `term`      | Exact match              | No      | `WHERE column = value`              |
| `terms`     | Multiple exact values    | No      | `WHERE column IN (val1, val2)`     |

### 7.Print a data in a order (asc or desc) :
```sql
SELECT * FROM products
ORDER BY price ASC; 
```

```json
GET products/_search
{
 "query": {
   "match_all": {}
 },
 "sort": [
   {"price": "asc"}
 ]
}
```

### 8.Check the Null value from a table/index :
```sql
SELECT * FROM products WHERE category IS NULL;
SELECT * FROM products WHERE category IS NOT NULL;
```

```json
GET products/_search
{
  "query": {
    "exists": {
      "field": "category" // in oepnsearch exists  is used to check the null values
    }
  }
}

GET products/_search
{
 "query": {
   "bool": {
     "must_not": {
       "exists": {
         "field": "category"
       }
     }
   }
 }
}
```

```json
//Price ≥ 1000 , should contain name ,Sort descending , Return only name, price, category
GET products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "range": {
            "price": {
              "gte": 1000
            }
          }
        } ,
        {
          "exists": {
            "field": "name"
          }
        }
      ]
    }
  } ,
  "sort": [
    {
      "price": {
        "order": "asc"
      }
    }
  ] ,
  "_source":["name","price","category"]
}
```


### 9.Print a specifiq data (skip first 3 and print next 5)from a table/index :
```sql
SELECT * FROM products
ORDER BY price ASC
OFFSET 3      
LIMIT 5;      
```

```json
GET products/_search
{
 "query": {
   "match_all": {}
 },
 "sort": [
   {"price":"asc"}
 ],
 "from": 3,
 "size": 5
}
```


### 10.Multiple exact values filter :
```sql
SELECT * FROM products
WHERE id IN (1,5,8,9);
```

```json
GET products/_search
{
  "_source":["name","price","id"] ,
  "query": {
    "terms": {
      "id": [
        1,5,9,8
      ]
    }
  },
  "sort": [
    {
      "id": {
        "order": "asc"
      }
    }
  ]
}
```


### 11.Alias the index name :
```sql
SELECT *
FROM products AS p
WHERE p.price = 1000;
```

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "products",
        "alias": "product_list"
      }
    }
  ]
}
```

### 12.Dlete a single data :
```sql
DELETE FROM products
WHERE id = 1;
```

```json
DELETE products/_doc/101
```

### 13.Delete multiple data :
```sql
DELETE FROM products
WHERE category = 'electronics';
```

```json
POST products/_delete_by_query
{
 "query": {
   "term": {
     "category": "electronics"
   }
 }
}
```


### 14.Update Data :
```sql
UPDATE products
SET price = 1000
WHERE id = 101;
```

```json
POST products/_update/101
{
 "doc": {
   "category": "Fashion"
 }
}
```

### 15.Delete index:
```sql
DROP TABLE products;
```

```json
DELETE customers
```


### 16.Multi Field mapping :

```json
"country": {
  "type": "text",
  "fields": {
    "keyword": {
      "type": "keyword"
    }
  }
}
```
Here the main field is country → text
subfield country.keyword → keyword
**Meaning:**
You can do a full-text search on country if you want:
```json
"match": { "country": "Bang" }  → matches "Bangladesh"
```
If you want, you can do exact match, filter, aggregation, sort with country.keyword:
```json
"term": { "country.keyword": "Bangladesh" }
```
This is called multi-field mapping.
A field can contain text + keyword together.
Benefit: Two types of search possible with the same field.
