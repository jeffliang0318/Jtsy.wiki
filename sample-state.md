# Sample State

```javascript
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "nut",
        description: "M14"
      },
      2: {
        id: 2,
        title: "bolt",
        author_id: "Head bolt"
      },
      3: {
        id: 3,
        title: "rails",
        author_id: "for linear motions use"
      }
    },
    users: {
      11: {
        id: 11,
        username: "Gina"
      }
      23: {
        id: 23,
        username: "DonDon"
      },
      25: {
        id: 25,
        username: "Katie"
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