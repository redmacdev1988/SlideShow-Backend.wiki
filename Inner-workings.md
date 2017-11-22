We use Node JS on the backend. It connects to a MongoDB database.

We use **express** to route web requests on urls paths to function handlers. Specifically, we use express to receive web requests, then route them to our controller for processing, and thus, make changes to the mongo db accordingly. 

We use **bodyParser** to parse the data from the request object's body property. In other words, it "parse incoming request bodies in a middleware before your handlers, available under the req.body property".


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

### Controller

In our controller class, we implement functions that handles the web requests. New pictorials are created with data parameters from the body. This signifies that we allocate Pictorial model object on the heap, and then we call method save in order to create this data in the database.

    var new_pictorial = new Pictorial(req.body);
    new_pictorial.save(function(err, pictorial) {
        ...
    }

When we want to find/findById/findOneAndUpdate/remove for a pictorial, we do so on the standard model returned by mongoose's model method.

    Pictorial = mongoose.model('Pictorial');



### Redirecting to Confirmation Pages

Say after 

    exports.create_a_pictorial = function(req, res) {
        // code
        new_pictorial.save(function(err, pictorial) {
            // code 
            res.render( 'admin/pictorial-created.html', { status: "successfully uploaded"} );
        });
    };


