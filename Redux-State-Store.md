```js
store = {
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
```