## **Done**

- [ ] Create in CRUD

[Crud.js](https://github.com/maceyraejones/test-monkey/blob/main/backend/routes/Crud.js)

```
router.get('/', (req, res) =>{

    res.render("index", {title: "home page"});  
 
});

router.get('/create', (req, res) =>{  
 
    res.render("add_animals", {title:"add animals"});  
 
});

module.exports = router;
```

- [ ] Connect to Database

[db.js](https://github.com/maceyraejones/test-monkey/blob/main/backend/connect/db.js)

```
const mongoose = require("mongoose");

MONGO_URI = "mongodb+srv://vpham:vpham@cluster0.yqbww.mongodb.net/test";

const connectDB = async() =>{

    try {
        await mongoose.connect(MONGO_URI,{

            useNewUrlParser: true,
            useUnifiedTopology: true,
            // useCreateIndex: true,
            // useFindAndModify: true,
        });
console.log('DB connected')
        } catch (error){
            console.error('DB failed')
        }   
}
module.exports = connectDB;
```

## **To Do**

- [ ] Delete random textbox 

![cap2](https://user-images.githubusercontent.com/89227313/162195043-aa2b8b81-2382-4d54-87ec-0a09c8aa1cb6.PNG)

- [ ] Provide instructions

* Tell users how to swipe and what direction does what (swiping left skips, while swiping right selects)
* Once selected, tell users how to add to cart

- [ ] Better user interface

* Text above images
* Text does not cover other text

![cap3](https://user-images.githubusercontent.com/89227313/162196082-b479e8d0-b2b2-4220-9694-2b3234161e5c.PNG)

- [ ] Add React

[How to Add React](https://reactjs.org/docs/add-react-to-a-website.html)

- [ ] Add more animals

* Add images to swipe through (dogs, cats, other)
* Add real names
* Add ages

- [ ] Remove ending text

![cap1](https://user-images.githubusercontent.com/89227313/162195120-83960d28-b2de-408d-8ee9-219872ce34e2.PNG)

- [ ] Like feature

* Give users an option to "like" the animal with a thumbs up symbol 👍 

- [ ] Deploy on Heroku
 
* Final product
