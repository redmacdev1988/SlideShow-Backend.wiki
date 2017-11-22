We use Node JS on the backend. It connects to a MongoDB database.

### Model

We first start off by defining the model. 

Our pictorial should have a **name**, which a unique string id that identifies us. 
A **fileName**, which is basically the name with an extension appended to it. 
Finally, **description** text, which describes the image.

We denote this model with the name **Pictorial**.

### Routes

When the browser makes request such as GET on a certain url, we catch them. For example if a front end app makes a GET request on url /pictorials/beijing-tower, it will hit:

    app.route('/pictorials/:pictorialId')
    .get(pictorialList.read_a_pictorial)

which means node/express will route this request to function pictorialList.read_a_pictorial. pictorialList is simply a variable that denotes all the exported functions for use in the pictorialControlelr.js file.

    var pictorialList = require('../controllers/pictorialController');

### 





