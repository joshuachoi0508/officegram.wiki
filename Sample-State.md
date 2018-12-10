```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "MichaelScott",
        bio: "That's what she said",
        img_url: "https://sample.com"
      }
      2: {
        id: 2,
        username: "DwightSchrute",
        bio: "Assistant Regional Manager, beet farmer, and a Lackawanna County Volunteer Sheriff's Deputy",
        img_url: "https://sample.com"
      },
      3: {
        id: 3,
        username: "JimHarper",
        bio: "Dwight tried to kiss me",
        img_url: "https://sample.com"
      },
      4: {
        id: 4,
        username: "PamBeesly",
        bio: "I miss going to Chili's",
        img_url: "https://sample.com"
      }
    }
  },
  images: {
    1: {
      id: 1,
      body: "World's best boss",
      user_id: 1,
      image_url: 'https://sample.com'
    },
    2: {
      id: 2,
      body: "Beets are riping well this season",
      user_id: 2,
      image_url: 'https://sample.com'
    },
    3: {
      id: 3,
      body: "I'm a facebook",
      user_id: 3,
      image_url: 'https://sample.com'
    }
  },
  likes: {
    1: {
      id: 1,
      image_id: 1,
      user_id: 2
    },
    2: {
      id: 2,
      image_id: 2,
      user_id: 1
    }, 
    3: {
      id: 3,
      image_id: 1,
      user_id: 4
    }
  },
  comments: {
    1: {
      id: 1,
      image_id: 1,
      user_id: 2,
      body: "Awesome!"
    },
    2: {
      id: 2,
      image_id: 2,
      user_id: 1,
      body: "Greate!"
    }, 
    3: {
      id: 3,
      image_id: 1,
      user_id: 4
      body: "Nice!"
    }
  },
  follows: {
    1: {
      id: 1,
      user_id:1, 
      follower_id: 2
    },
    2: {
      id: 2,
      user_id:1, 
      follower_id: 3
    }, 
    3: {
      id: 3,
      user_id:3, 
      follower_id: 1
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