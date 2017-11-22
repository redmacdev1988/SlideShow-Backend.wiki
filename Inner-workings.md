We use Node JS on the backend. It connects to a MongoDB database.

We use **express** to route web requests on urls paths to function handlers. Specifically, we use express to receive web requests, then route them to our controller for processing, and thus, make changes to the mongo db accordingly. 

We use **bodyParser** to parse the data from the request object's body property. In other words, it "parse incoming request bodies in a middleware before your handlers, available under the req.body property".

An example can be seen [here](http://shanghaiseagull.com/index.php/2017/11/21/using-request-object-to-make-web-requests/)

### Model

We first start off by defining the model. 

* Our pictorial should have a **name**, which a unique string id that identifies us. For example, there can only be one pictorial with the name "beijing-tower".

* A **fileName**, is the unique id with an extension appended to it. If a pictorial has the unique id "beijing-tower", then its fileName would be beijing-tower.jpg, or beijing-tower.png

* Finally, **description** text describes the image.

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

Say after we saved a new pictorial, we want to bring the user to a new page. This is done by sending a web page with the response object to be rendered on the client side. We specify what page we want to the user to see by using **ejs** templating. We specify which folder has these templates.  

    app.set('view engine', 'ejs');
    app.engine('html', require('ejs').renderFile);
    app.set('views', __dirname + '/views');

Then we use them via the render method on the response object. The parameters identify the location of the template, and pass the dictionary of data through.

    exports.create_a_pictorial = function(req, res) {
        // code
        new_pictorial.save(function(err, pictorial) {
            // code 
            res.render( 'admin/pictorial-created.html', { status: "successfully uploaded"} );
        });
    };

pictorial-created.html file is then rendered on the client side. In order to use the data we passed through
we use this templating to generate HTML markup with plain JavaScript like so:

    <h1>Pictorial created: <%= status %></h1>

Thus, this is how we can use templating to have the browser redirect and render web pages.

