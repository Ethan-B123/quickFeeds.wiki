# Sample State
```javascript
{
  entities: {
    articles: {
      1: {
        id: 1,
        title: "100 cryptocurrencies described in four words or less",
        url: "https://techcrunch.com/2017/11/19/100-cryptocurrencies-described-in-4-words-or-less/?ncid=rss",
        description: "This list describes cryptocurrencies. Each gets four...",
        image: "https://tctechcrunch2011.files.wordpress.com/2017/06/cryptocurrency2.png",
        published: 2017-11-16 15:56:00
      },
      2: {
        id: 2,
        title: "17 STEM-focused gifts to inspire kids to learn coding and love robotics",
        url: "https://techcrunch.com/gallery/17-stem-focused-gifts-to-inspire-kids-to-learn-coding-and-love-robotics/?ncid=rss",
        description: "This year’s STEM gift guide reflects the boom in ‘educational’ techie toys — featuring programmable and...",
        image: "https://tctechcrunch2011.files.wordpress.com/2017/11/gg17-engineer.png?w=1360",
        published: 2017-11-16 15:46:00
      },
      3: {
        id: 3,
        title: "The battle for control of data could be just starting",
        url: "https://techcrunch.com/2017/11/19/the-battle-for-control-of-data-could-be-just-starting/?ncid=rss",
        description: "Companies like Facebook, Google and Amazon happily take our data in exchange for convenience, lower prices or free services...",
        image: "https://tctechcrunch2011.files.wordpress.com/2017/11/gettyimages-481363000.jpg?w=1360",
        published: 2017-11-16 15:46:00
      },
    },
    feeds: {
      3: {
        id: 3,
        sourceUrl: "http://rss.nytimes.com/services/xml/rss/nyt/World.xml",
        description: null,
        title: "NYT > World",
        image: "https://static01.nyt.com/images/misc/NYT_logo_rss_250x40.png"
      },
      5: {
        id: 3,
        sourceUrl: "http://www.reddit.com/.rss",
        description: null,
        title: "reddit: the front page of the internet",
        image: null
    },
    collections: {
      1: {
        id: 1,
        name: "News",
        feeds: [ 1, 9, 15, 30, 42 ]
      }
      8: {
        id: 8,
        name: "Sports",
        feeds: [ 2, 5, 35, 63, 72 ]
      }
    },
    user: {
      15: {
        id: 15,
        username: "jill",
        collections: [ 1, 8, 15, 32 ],
        img_url: "http://www.google.com/some_pic.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: {
    currentUser: {
      id: 25,
      username: "blue_hawk",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}
```