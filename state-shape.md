# Redux State Shape

```javascript
{ 
  entities: { 
    users: { 
      1: { 
       id: 1,
       username: 'Fares',
       reviewIds: [1,2], 
       orderIds: [3,4],
       cartId: 1
      },
    }, 
    orders: { 
      3: { 
        id: 3, 
        userId: 1, 
        productId: 1,
      }, 
      4: { 
        id: 4, 
        userId: 4, 
        productId: 2, 
      },
    }
  }
}
```
