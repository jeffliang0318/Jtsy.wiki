# Sample State

```javascript
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "nut",
        description: "M14 nut",
        price: 2.25,
        quantity: 100,
        usedId: 2,
        shoppingCartId: 1
      },
      2: {
        id: 2,
        title: "bolt",
        description: "Head bolt",
        price: 3.99,
        quantity: 200,
        usedId: 3,
        shoppingCartId: 2
      },
      3: {
        id: 3,
        title: "rails",
        description: "for linear motions use",
        price: 50.50,
        quantity: 15,
        usedId: 3,
        shoppingCartId: 1
      }
    },
    users: {
      1: {
        id: 1,
        username: "Gina",
        email: "gina@gmail.com"
      }
      2: {
        id: 2,
        username: "DonDon",
        email: "don@gmail.com"
      },
      3: {
        id: 3,
        username: "Katie",
        email: "katie@gmail.com"
      }
    },
    shoppingCarts: {
      1: {
        id: 1,
        userId:1
      }
      2: {
        id: 2,
        userId:2
      },
      3: {
        id: 3,
        userId:3
      }
    },
    reviews: {
      1: {
        id: 1,
        title: "Awesome",
        content: "The quality is so good, I use this M14 nuts a lot, and they never fail me",
        score: 5,
        usedId: 2,
        productId: 1
      },
      2: {
        id: 2,
        title: "SMOOTH!!",
        content: "this linear rails are perfect for my backyard projects!",
        score: 4,
        usedId: 2,
        productId: 3
      },
      3: {
        id: 3,
        title: ".....",
        content: "only 5 out 20 works, something wrong with the thread",
        score: 2,
        usedId: 2,
        productId: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    productForm: ["Product title cannot be blank"],
  },
  session: {
    id: 57,
    username: "Jeff",
  }
}
```