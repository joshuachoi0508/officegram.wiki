```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "MichaelScott",
        bio: "That's what she said",
        imgUrl: "https://sample.com"
      }
      2: {
        id: 2,
        username: "DwightSchrute",
        bio: "Assistant Regional Manager, beet farmer, and a Lackawanna County Volunteer Sheriff's Deputy",
        imgUrl: "https://sample.com"
      },
      3: {
        id: 3,
        username: "JimHarpert",
        bio: "Dwight tried to kiss me",
        imgUrl: "https://sample.com"
      },
      4: {
        id: 4,
        username: "PamBeesly",
        bio: "I miss going to Chili's",
        imgUrl: "https://sample.com"
      }
    },
    images: {
      1: {
        id: 1,
        body: "World's best boss",
        userId: 1,
        imageUrl: 'https://sample.com'
      },
      2: {
        id: 2,
        body: "Beets are riping well this season",
        userId: 2,
        imageUrl: 'https://sample.com'
      },
      3: {
        id: 3,
        body: "I'm a facebook",
        userId: 3,
        imageUrl: 'https://sample.com'
      }
    },
    likes: {
      1: {
        id: 1,
        imageId: 1,
        userId: 2
      },
      2: {
        id: 2,
        imageId: 2,
        userId: 1
      },
      3: {
        id: 3,
        imageId: 1,
        userId: 4
      }
    },
    comments: {
      1: {
        id: 1,
        imageId: 1,
        userId: 2,
        body: "Awesome!"
      },
      2: {
        id: 2,
        imageId: 2,
        userId: 1,
        body: "Greate!"
      },
      3: {
        id: 3,
        imageId: 1,
        userId: 4
        body: "Nice!"
      }
    },
    follows: {
      1: {
        id: 1,
        userId:1,
        followerId: 2
      },
      2: {
        id: 2,
        userId:1,
        followerId: 3
      },
      3: {
        id: 3,
        userId:3,
        followerId: 1
      }
    }
  },
  ui: {
    modal: true/false
  },
  errors: {
    session: ["Incorrect username or password"]
  },
  session: {
    id: 1
  }
}
```