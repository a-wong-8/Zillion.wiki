```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "john@aa.com"
      },
      2: {
        id: 2,
        email: "housebuyer@yahee.com"
      }
    },
    listings: {
      1: {
        id: 1,
        owner_id: 2,
        street_address: "15525 Maubert Ave",
        city: "San Leandro",
        state: "CA",
        zip code: 94578,
        bed: 3,
        bath: 1,
        sqft: 884,
        lot_size: 5227,
        type: "single-family",
        description: "Welcome to this charming single-family residence.",
        price: 675000,
        year_built: 1948
      },
       2: {
        id: 2,
        owner_id: 3,
        street_address: "981 Purdue St",
        city: "San Leandro",
        state: "CA",
        zip code: 94579,
        bed: 3,
        bath: 1,
        sqft: 1081,
        lot_size: 5227,
        type: "single-family",
        description: "Washington Manor home with convenient access.",
        price: 772800,
        year_built: 1951
      }
    },
    saves: {
      1: {
        listing_id: 1,
        user_id: 1,
      },
      2: {
        listing_id: 2,
        user_id: 2,
      }
    }
  },
  errors: {
    login: ["Please enter a valid email"],
    login: ["password must be longer than 6 characters"]
  },
  session: {
    currentUserId: 2
  }
}
