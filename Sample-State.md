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
        street_address: "91959 Collins Rue, Corystad, KS 28652-9050",
        city: San Leandro,
        state: CA,
        zip code: ,
        bed: ,
        bath: ,
        sqft: ,
        lot_size: ,
        type: ,
        description: "Numquam dolorem omnis culpa.",
        price: 200000,
        year_built: 1970,
        days_on_market: 21
        created_at: ,
        updated_at: ,
      },
      2: {
        id: 2,
        uploader_id: 1,
        address: "Apt. 244 48706 Emilio Avenue, Port Darinmouth, OK 75222-8468",
        description: "Placeat pariatur sed architecto.",
        status: "For Rent",
        price: 1000,
        type: "Apartment",
        sqft: 700,
        daysOnMarket: 10
      }
    },
    searches: {
      1: {
        id: 1,
        userId: 2,
        streetAddress: null, 
        city: "Corystad", 
        state: null, 
        postalCode: null,
        status: "For Sale",
        price: 200000,
        type: "House",
        sqft: 2000,
        lotSize: null,
        yearBuilt: 1970
      }
    },
    saves: {
      1: {
        id: 1,
        userId: 1,
        listingId: 1
      },
      2: {
        id: 2,
        userId: 2,
        listingId: 2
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
