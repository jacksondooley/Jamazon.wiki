# Sample State

```
{
  entities:{
    users:{
            1:{
                id: 1,
                email: 'kyle@hotmail.com',
                name: 'Kyle McKyle'
              },
            2:{
                id: 2,
                email: 'someone2@hotmail.com',
                name: 'Amin Aminerseen'
              },
            3:{
                id: 3,
                email: 'gilfoyle@hotmail.com',
                name: 'Jim Jimbo'
              }
          },
    products:{
                1:{
                  id: 1,
                  name: 'Carrot',
                  description: 'Fresh',
                  category: 'grocery',
                  price: 3.99
                },
                2:{
                  id: 2,
                  name: 'mechanical keyboard',
                  description: 'fastest and loudest',
                  category: 'technology',
                  price: 129.99
                },
                3:{
                  id: 3,
                  name: 't-shirt',
                  description: 'uniqlo's finest',
                  category: 'apparel',
                  price: 29.99
                }
            },
    reviews:{
                1: {
                  id: 1,
                  user_id: 3,
                  product_id: 1,
                  body: 'this carrot was so good, that I ate it',
                  rating: 3
                },
                2: {
                  id: 2,
                  user_id: 1,
                  product_id: 2,
                  body: 'I like how this is a loud and fast keyboard',
                  rating: 5
                },
                3: {
                  id: 3,
                  user_id: 2,
                  product_id: 3,
                  body: 'I wear shirt',
                  rating: 5
                }
            },
    cart:{
                1: {
                  id: 1,
                  user_id: 2,
                  product_id: 1,
                  quantity: 70
                },
                2: {
                  id: 2,
                  user_id: 3,
                  product_id: 1,
                  quantity: 100
                }
             }
  },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect email or password"],
      reviewForm: ["review must be at least one character"],
    },
    session: { currentUserId: 2 }
}

```