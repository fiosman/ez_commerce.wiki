# Redux State Shape

```javascript
{ 
  entities: { 
    users: { 
      1: { 
       id: 1,
       username: 'Fares',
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
        userId: 1, 
        productId: 2, 
      },
    }, 
    cart: { 
      1: { 
        id: 1, 
        carItemIds: [1,2]
      }
    }, 
    products: { 
      1: { 
        id: 1, 
        body: "MX-39000, the ultimate gaming experience", 
        price: 1999.99,
        reviewIds: [],
      }, 
      2: { 
        id: 2, 
        body: "Boost your energy with Monster energy", 
        price: 4.99,
        reviewIds: [2]
      },
    }, 
    reviews: { 
     1: { 
       id: 1,
       user_id: 1,
       product_id: 5,
       body: "Best product ever", 
       rating: 5
     }, 
     2: { 
       id: 2, 
       user_id: 1, 
       product_id: 2,
       body: "I feel good after drinking this", 
       rating: 4
     }, 
  }, 
  session: { 
    currentUserId: 1
  }, 
  errors: { 
    session: ["Incorrect username/password credentials"], 
    review: ["You must leave a rating"],
  }, 
  ui: { 
    filters: { 
      categories: ["Misc"], 
      minPrice: 1, 
      maxPrice: 2000,
      minRating: 3,
    },  
  }
}
```
