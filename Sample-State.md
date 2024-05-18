Sample State
=============

``` 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "user123",
        email: "user123@example.com",
        password_digest: "hashedpassword123",
        session_token: "sessiontoken123",
      },
      2: {
        id: 2,
        username: "another_user",
        email: "another_user@example.com",
        password_digest: "hashedpassword456",
        session_token: "sessiontoken456",
      }
    },
    products: {
      1: {
        id: 1,
        name: "Product A",
        price: 19.99,
        quantity: 10,
        image_url: "https://example.com/product_a.jpg",
        seller_id: 1,
        cart_id: 1,
      },
      2: {
        id: 2,
        name: "Product B",
        price: 29.99,
        quantity: 5,
        image_url: "https://example.com/product_b.jpg",
        seller_id: 2,
        cart_id: 1,
      }
    },
    reviews: {
      1: {
        id: 1,
        title: "Great product",
        body: "I love this product, it's amazing!",
        rating: 5,
        product_id: 1,
        buyer_id: 2,
      },
      2: {
        id: 2,
        title: "Could be better",
        body: "Product B didn't meet my expectations.",
        rating: 3,
        product_id: 2,
        buyer_id: 1,
      }
    },
    cart: {
      1: {
        id: 1,
        customer_id: 1,
      }
    }
  },
  ui: {
    loading: false,
    modal: false
  },
  errors: {
    login: [],
    productForm: [],
    reviewForm: []
  },
  session: {
    currentUserId: 1
  }
};