# DATA MODEL 
```

  const userSchema = new mongoose.Schema({
    name: {
      type: String,
      required: [true, 'Name is required']
    },

    email: {
      type: String,
      required: [true, 'Email is required'],
      validate: {
        validator(value) {
          return /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-	zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$/.test(value)
        }
      },
      unique: [true, 'This is email is registered']
    },

    password: {
      type: String,
      required: true
    },

    date_of_birth: {
      type: Date,
      required: true
    },

    gender: {
      type: String,
      required: true
    },

    favourite_centers: [{
      type: mongoose.Schema.Types.ObjectId,
      ref: centerSchema
    }],

    createdAt: {
      type: Date,
      default: Date.now() // Get a timestamp :)
    }
  })


  const centerSchema = new mongoose.Schema({
    name: {
      type: String,
      required: true
    },
    direction: {
      type: String,
      required: false
    }, 
    province: {
      type: String,
      required: true
    }, 
    schedule: {
      type: String,
      required: false
    },
    email: {
      type: String,
      required: false
    },
    phone: {
      type: String,
      required: false
    },
    social_fb: {
      type: String,
      required: false
    },
    social_insta: {
      type: String,
      required: false
    },
    social_web: {
      type: String,
      required: false
    },
    description: {
      type: String,
      required: true
    },
    opinion: [OpinionSchema],
    teachers: {
      type: [String],
      required: false
    },
    type_of_yoga: [{
      type: mongoose.Schema.Types.ObjectId,
      ref: yogaTypeSchema
    }],
    price_range_min: {
      type: Number,
      required: false
    },
    price_range_max: {
      type: Number,
      required: false
    },
    google_map_embed_iframe: String,
    geo: {
      type: [Number],
      index:'2dsphere',
      required: false
    }
  })

  const yogaTypeSchema = new mongoose.Schema({
    name: {
      type: String,
      required: true,
      unique: true
    }
  })

  const opinionSchema = new mongoose.Schema({
    user: {
      type: mongoose.Schema.Types.ObjectId
      ref: userSchema 
    },
    text: String,
    rate: {
      type:Number,
      min:0,
      max:5
    }
  })



  const productSchema = new mongoose.Schema({
    name: String,
    size: {
      type: String,
      required: false
    },
    description: {
      type: String,
      required: true
    },
    color: {
      type: String,
      required: false
    },
    photo: String(url imagen),
    type: {
      type: String(man / woman / accesories),
      required: true
    },
  })

```