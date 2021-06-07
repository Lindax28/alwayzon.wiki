```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "Mickey",
                last_name: "Mouse",
                email: "mickey@gmail.com"
            },
            2: {
                id: 2,
                first_name: "Donald",
                last_name: "Duck",
                email: "donald@gmail.com"
            },
            3: {
                id: 3,
                first_name: "Bugs",
                last_name: "Bunny",
                email: "bugs@gmail.com"
            }
        },
        products: {
            1: {
                id: 1,
                name: "water bottle",
                description: "Holds lots of water.",
                category: "Sports & Outdoors",
                price: 19.50,
                imageUrl: "https://bottle.jpg"
                reviewIds: [3]
            },
            2: {
                id: 2,
                name: "lotion",
                description: "Gets the job done.",
                category: "Beauty & Skincare",
                price: 12.80,
                imageUrl: "https://lotion.jpg"
                reviewIds: [2]
            },
            3: {
                id: 3,
                name: "hammer",
                description: "Goes great with nails.",
                category: "Tools & Home Improvement",
                price: 10.25,
                imageUrl: "https://hammer.jpg"
                reviewIds: [1]
            }
        },
        cartItems: {
            1: {
                id: 1,
                userId: 2,
                productId: 3,
                quantity: 2
            },
            2: {
                id: 2,
                userId: 3,
                productId: 1,
                quantity: 1
            },
            3: {
                id: 3,
                userId: 2,
                productId: 2,
                quantity: 3
            }
        },
        reviews: {
            1: {
                id: 1, 
                userId: 2,
                productId: 3,
                rating: 4,
                title: "Great hammer!",
                body: "I'll need more nails."
            },
            2: {
                id: 2, 
                userId: 1,
                productId: 2,
                rating: 3,
                title: "Smells good",
                body: "It smells good but tastes horrible."
            },
            3: {
                id: 3, 
                userId: 3,
                productId: 1,
                rating: 5,
                title: "Great for holding water",
                body: "Now I no longer have to use my pockets."
            }
        },
        ui: {
            loading: true/false,
            modal: true/false
            },
        errors: {
            login: ["Incorrect username and/or password"],
            signup: ["Email is already taken"],
            reviewForm: ["Rating cannot be blank", "Review title cannot be blank", "Review cannot be blank"],
            },
        session: { id: 25 }
    }
}
