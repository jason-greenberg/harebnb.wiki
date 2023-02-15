# HareBnB Store Shape:

```javascript
store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      }
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
    // When on the user's spots, use the userSpots slice.
    userSpots: {
      [spotId]: {
        spotData,
    }
  },
  reviews: {
    // When on a single spot, use the spot slice.
    spot: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    },
    // When on the user's reviews, use the user slice.
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
    },
  },
}
```
