```js
{
  entities: {
    donuts: {
      1: {
        id: 1,
        name: “blueberry-basil”,
        type: "brioche",
        price: 5.50,
        description: "buy this donut"
      },
      2: {
        id: 2,
        name: “chocolate bergamot”,
        type: "old-fashioned",
        price: 6.00,
        description: "this is definitely a donut"

      },
      3: {
        id: 3,
        body: “passionfruit cake”,
        type: "vegan",
        price: 6.50,
        description: "yum!"
      }
    },
    users: {
      11: {
        id: 11,
        username: “donut_lover”,
        email: "DREAM@hotmail.com"
      },
      25: {
        id: 25,
        username: “offduty_cop”,
        email: "crumbsinmycar@yahoo.com"
      }
    },
    usersDonuts: {
        1: {
           id: 1,
           userId: 2,
           donutId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: [“Incorrect username/password combination”]
  },
  session: { currentUserId: 25 }
}
```