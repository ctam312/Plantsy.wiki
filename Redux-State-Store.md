```js
store = {

//1ST FEATURE(FULL CRUD)
  session: {},
  plants: {
    allPlants: {
      [plantId]: {
        plantData,
      },
    },
    singlePlant: {
      plantData,
      PlantImages: [imagesData],
      User: {
        ownerData,
      },
    },
  },

//2ND FEATURE(FULL CRUD)
  reviews: {
    plant: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    },
    user: { // might not need user data
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Plant: {
          plantData,
        },
        ReviewImages: [imagesData],
      },
    },
  },

  // 3RD FEATURE (CART)
  shoppingCart: {
    data: {
      [cartItemId]: {
        quantity,
        sessionId,
        Plant: {
          plantData,
        },
      },
      optionalOrderedList: [],
    },
  },

  // 4TH FEATURE (SEARCH)
  search: {
    results: {
      [plantId]: {
        plantData,
      },
    },
    optionalOrderedList: [],
  },


```