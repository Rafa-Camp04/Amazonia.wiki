Sample State
=============

```javascript...
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "user123",
      },
      2: {
        id: 2,
        username: "another_user",
      }
    },
    products: {
      1: {
        id: 1,
        name: "Product A",
        price: 19.99,
        quantity: 10,
        imageUrl: "https://example.com/product_a.jpg",
        sellerId: 1,
        cartId: null,
      },
      2: {
        id: 2,
        name: "Product B",
        price: 29.99,
        quantity: 5,
        imageUrl: "https://example.com/product_b.jpg",
        sellerId: 2,
        cartId: 1,
      }
    },
    reviews: {
      1: {
        id: 1,
        title: "Great product",
        body: "I love this product, it's amazing!",
        rating: 5,
        productId: 1,
        buyerId: 2,
      },
      2: {
        id: 2,
        title: "Could be better",
        body: "Product B didn't meet my expectations.",
        rating: 3,
        productId: 2,
        buyerId: 1,
      }
    },
    cart: {
      1: {
        id: 1,
        customerId: 1,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    productForm: ["Product Image is required", "Quantity is required", "Name cannot be blank", "A price is required"],
    reviewForm: ["Review body cannot be blank", "Review title cannot be blank", "Rating is required"]
  },
  session: {
    currentUserId: 1
  }
};
```)