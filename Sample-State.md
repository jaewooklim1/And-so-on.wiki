  ```{
entities: {
    users: {
      11: {
        id: 11,
        name: "Doug Jones",
        email: "dougjones@gmail.com",
      },
      12: {
        id: 12,
        name: "Bob Smith",
        email: "bobsmith@yahoo.com",
      },
      13: {
        id: 13,
        name: "Kelly Rivers",
        email: "Kellyrivers@aol.com
      },
},
products: {
     1: {
        id: 1,
        title: "hamster wheel",
        owner_id: 4,
        price: "$29.99"
        category: "pet toys",
        inventory: "50",      
      },
      2: {
        id: 2, 
        title: "hot wheels car",
        owner_id: 3,
        product_info: "is a toy for a child",
        price: "$5.99"
        category: "children's toys",
        inventory: "24",    
      },
      3: {
        id: 3,
        title: "Logitech Keyboard",         
        owner_id: 5,
        product_info: "USB keyboard made by logitech. RGB"
        price: "$75.99"
        category: "computer accessories",
        inventory: "154",   
      },
      4: {
        id: 4,
        title: "pack of 12: face masks",         
        owner_id: 6,
        product_info: "helps stop spread of germs"
        price: "$15.99"
        category: "health and well-being",
        inventory: "152,154",   
      }
 },
 productsReviews: {
     1: {
        id: 1,
        rating: 3/10,
        body: "this hamster water bottle didn't work well at all. Broken on arrival",
        username: "hamsterguy151"
        created_at: "01/14/2021"
        user_id: 25,
        product_id: 15,             
      },
     2: {
        id: 2,
        rating: 9/10,
        body: "The speakers I ordered worked fantastically. Almost blew out my eardrums with the solid bass. A+++++",
        username: "ihavetinnitus151"
        created_at: "05/05/2020"
        user_id: 16,
        product_id: 52,    
     },
},
 productsInCart: {
     1: {
        id: 1
        quantity: 1,
        product_id: 5,
        user_id: 3
     },
     2: {
        id: 2
        quantity: 51,
        product_id: 2,
        user_id: 5
     },
     3: {
        id: 3
        quantity: 15,
        product_id: 62,
        user_id: 1
     },
   },
},
  ui: {
    loading: true/false,
    modal: "signup"
},
  session: {
    currentUserId: 15,
    itemsInCart: 4
},
errors: {
    login: ["Your username/password combination is incorrect. Please try again"],
    email: ["email must be filled in"],
    password: ["password cannot be less than 6 characters"],
    product: ["product is out of stock, please check back later"],
    productReviews: ["Review must have a rating"],
   }
}
   