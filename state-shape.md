# Redux State Shape

```javascript
{ 
  entities: { 
    users: { 
      1: { 
       id: 1,
       username: 'Fares',
       isAdmin: true
      },
    }, 
    cart: { 
      1: { 
        id: 1, 
        user_id: 2, 
        lineItemIds: [10]
      }
    }, 
    lineItems: { 
      10: { 
        id: 10, 
        cart_id: 1,
        product_id: 2, 
        quantity: 3
      }
    },   
    products: { 
      1: { 
        id: 1, 
        body: "MX-39000, the ultimate gaming experience", 
        price: 1999.99,
        reviewIds: [],
        category_id: 2, 
        avgRating: 4, 
        imageUrl: "...", 
        title: "MX-3900", 
      }, 
      2: { 
        id: 2, 
        body: "Boost your energy with Monster energy", 
        price: 4.99,
        reviewIds: [2], 
        category_id: 1, 
        avgRating: 1, 
        imageUrl: "...", 
        title: "Monster Energy Drink",
      },
    },
    categories: { 
      1: { 
        id: 1, 
        tagging: "Misc"
      }, 
      2: { 
        id: 2, 
        tagging: "Electronics"
      }, 
    },
    reviews: { 
     1: { 
       id: 1,
       author: "Fares",
       product_id: 5,
       body: "Best product ever", 
       rating: 5,
     }, 
     2: { 
       id: 2,
       author: "Fares", 
       product_id: 2,
       body: "I feel good after drinking this", 
       rating: 4,
     }, 
  }, 
  session: { 
    currentUserId: 1
  }, 
  errors: { 
    category: [], 
    lineItem: [],
    product: ["Body can't be blank"],
    session: ["Incorrect username/password credentials"], 
    review: ["You must leave a rating"],
  }, 
  filters: { 
    categories: [], 
    price: "",
    search: "",
  },  
  loading: { 
    detail: { 
     reviews: false, 
    },
    index: { 
     products: true,       
    }, 
  } 
}
```
