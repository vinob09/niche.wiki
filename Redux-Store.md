## Example of State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   allProducts: {
      1: {
         id: 1,
         seller_id: 1,
         category_id: 1,
         name: 'Necklace',
         description: "fake but worth it",
         price: 100
      },
      2: {
         id: 2,
         seller_id: 1,
         category_id: 2,
         name: 'Hair Clip',
         description: "looks like a row of books",
         price: 20
      },
      3: {
         id: 3,
         seller_id: 2,
         category_id: 3,
         name: 'Exhaust',
         description: "Titanium Exhaust",
         price: 1000
      }
   },
   currProduct: {
      1: {
         id: 3,
         seller_id: 2,
         category_id: 3,
         name: 'Exhaust',
         description: "Titanium Exhaust",
         price: 1000
      }
   },
   myProducts: {
      1: {
         id: 1,
         seller_id: 1,
         category_id: 1,
         name: 'Necklace',
         description: "fake but worth it",
         price: 100
      },
      2: {
         id: 2,
         seller_id: 1,
         category_id: 2,
         name: 'Hair Clip',
         description: "looks like a row of books",
         price: 20
      },
   },
   favorites: {
      1: {
         id: 1,
         product_id: 3
      }
   },
   categories: {
      1: {
         id: 1,
         category_name: 'Automotive'
      },
      2: {
         id: 2,
         category_name: 'Home'
      },
      3: {
         id: 3,
         category_name: 'Office'
      },
      4: {
         id: 4,
         category_name: 'Kids'
      },
   },
   reviews: {
      1: {
         id: 1,
         user_id: 2,
         product_id: 2,
         review: 'very good quality diamonds',
         star_rating: 5,
      }
   },
   shoppingCart: {
      1: {
         id: 1,
         user_id: 1,
         product_id: 3,
         quantity: 1
      },
   },
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```