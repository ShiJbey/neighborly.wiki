# Districts

Every settlement is subdivided into one or more districts. They are responsible for defining what characters, businesses, or residential buildings may spawn in that part of the settlement. They also track the number of characters living within residential buildings within the district. This data is used to gate when certain business types are available to spawn within the district. For example, a large department store is not going to spawn within a district that only has 3 characters living there.

Districts may be defined in JSON data files or directly within Python code. JSON is the preferred method because it allows for better portability. So, below we provide an example of how to define a business using JSON.

```json
{
  "market_district": {
    
  }
}
```