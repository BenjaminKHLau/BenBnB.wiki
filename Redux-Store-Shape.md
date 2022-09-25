```
store = {
  session: {
    user: {
      id,
      firstName,
      lastName,
      username,
      email,
      token
    }
  },
  spots: {
      spotId: {
        id,
        ownerId,
        address,
        city,
        state,
        country,
        lat,
        lng,
        name,
        description,
        price,
        createdAt,
        updatedAt,
        numReviews,
        avgStarRating,
        Images: {
          imageId: {
            id,
            imageableId,
            url
          }
        }
        Owner: {
          id,
          firstName,
          lastName
        }
      }
  },
  reviews: {
    reviewId: {
      id,
      review,
      stars,
      userId,
      spotId,
      createdAt,
      updatedAt,
      Images: {
        imageId: {
          id,
          imageableId,
          url
        }
      },
      User: {
        id,
        firstName,
        lastName
      }
    }
  }
}
```