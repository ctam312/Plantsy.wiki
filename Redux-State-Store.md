```js
store = {

//1ST FEATURE(FULL CRUD)
  session: {},
  shoppingCart: {
    data:
  }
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

//3RD FEATURE (ADD/DELETE)
  shoppingCart: {
    data:
  }

//4TH FEATURE (CREATE/READ)
??

```