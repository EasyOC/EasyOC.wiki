当你使用Lucene 查询时 可以通过指定的 Schema结构 返回 total 和 items

### Schema
``` JSON
{
  "type":"contentItem/Customer" ,
  "hasTotal": true
}

```

### query

```json
{
    "query": {
        "bool": {
            "must": [
                {
                    "term": { "Content.ContentItem.ContentType": "Customer" }
                },
                {
                    "term": { "Content.ContentItem.Published": 'true' }
                },
                {
                    "term": { "Content.ContentItem.Latest": "true" }
                }
            ],
            {% if filters %}
            "filter":[
                  {% for filter in filters %} 
                	{"{{filter.method}}": { "{{filter.key}}": "{{filter.value}}" }},
				  {% endfor %} 
            	]
            {% endif %}
        }
    }
  {% if from %}
    ,"from":{{from}}
  {% endif %}
  {%if size %}}
   ,"size":{{size}}
  {%endif%}  	
}
```

### Graphql 
``` Graphql
query MyQuery {
  crmCustomers {
    total
    items {
      custNum
      name
      industry {
        contentItems {
          displayText
        }
      }
    }
  }
}

```

### Result
``` 
{
  "data": {
    "crmCustomers": {
      "total": 2,
      "items": [
        {
          "custNum": "00001",
          "name": "Microsoft",
          "industry": {
            "contentItems": [
              {
                "displayText": "电子商务"
              }
            ]
          }
        },
        {
          "custNum": "0002",
          "name": "Google",
          "industry": {
            "contentItems": [
              {
                "displayText": "电子商务"
              }
            ]
          }
        }
      ]
    }
  }
}
```

### default content type query

![image](https://user-images.githubusercontent.com/15613121/172648435-6617a061-c975-4c35-88f0-75bbbf2a865f.png)
