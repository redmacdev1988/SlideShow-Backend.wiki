We use Node JS on the backend. It connects to a MongoDB database.

We use **express** to route web requests on urls paths to function handlers. Specifically, we use express to receive web requests, then route them to our controller for processing, and thus, make changes to the mongo db accordingly. 

We use **bodyParser** to parse the data from the request object's body property. In other words, it "parse incoming request bodies in a middleware before your handlers, available under the req.body property".

An example can be seen [here](http://shanghaiseagull.com/index.php/2017/11/21/using-request-object-to-make-web-requests/)

# Model

We first start off by defining the model. 

* Our pictorial is identified by a **name**, which is a unique string id. For example, there can only be one pictorial with the name "beijing-tower".

* A **fileName**, is the unique id with an extension appended to it. If a pictorial has the unique id "beijing-tower", then its fileName would be beijing-tower.jpg, or beijing-tower.png

* Finally, **description** text describes the image.

We denote this model with the name **Pictorial**.

# Routes

When the browser makes request such as GET on a certain url, we catch them. For example if a front end app makes a GET request on url /pictorials/beijing-tower, it will hit:

    app.route('/pictorials/:pictorialId')
    .get(pictorialList.read_a_pictorial)

which means node/express will route this request to function pictorialList.read_a_pictorial. pictorialList is simply a variable that denotes all the exported functions for use in the pictorialControlelr.js file.

    var pictorialList = require('../controllers/pictorialController');

# Controller

In our controller class, we implement functions that handles the web requests. New pictorials are created with data parameters from the body. This signifies that we allocate Pictorial model object on the heap, and then we call method save in order to create this data in the database.

    var new_pictorial = new Pictorial(req.body);
    new_pictorial.save(function(err, pictorial) {
        ...
    }

When we want to find/findById/findOneAndUpdate/remove for a pictorial, we do so on the standard model returned by mongoose's model method.

    Pictorial = mongoose.model('Pictorial');



# Redirecting to Confirmation Pages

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

# Uploading Images

Express can serve up files in a designated folder:

    app.use(express.static('Images'));

On our server side, the folder "Images" will be a place where images are kept, and served up by Express. These images are uploaded by users. Different client apps will have image urls in hand, and want to download and use those images back to the user.

For example, once a browser tries to access "http://xxx.1xx.8x.2x1/beijing-12-2013.jpg", it will come to our server, look in Images folder, and will try to locate the file "beijing-12-2013.jpg". Once the file is found, the browser will then proceed to download it. 

### But how we upload Images into that folder in the first place?

We use multer, a "middleware for handling multipart/form-data, which is primarily used for uploading files." This is for letting users upload their images onto the server.

    var multer = require('multer');


### 1. create a storage object

Storage is the returned object of multer's diskStorage method. diskStorage takes 2 function callbacks in order to specify what the user wants. 

* The first parameter (destination) is a function callback where we specify to the implementation via callback that we want the destination of the images stored to be in a folder called **Images**. 

* The second parameter (filename) is a function callback where the implementation gives us the file name. We don't need to change the name or manipulate it. So we simply pass it back to the callback to be processed.

        var Storage = multer.diskStorage({destination: function(req, file, callback) { 
            callback(null, "./Images");
        }, filename: function(req, file, callback) {
            // other code
            callback(null, file.originalname);
        }
        });

### 2. then use it to create a multer object

Once you specify how you want to store the file AND name the file name (filename) via callback functions, you then pass it into the "storage" property when constructing a Multer object. 

A multer object is returned and we have to specify to which uploader we want to apply them for. We are only dealing with 1 image, so we specify that the uploader's name is imgUploader, and that the max number of attachment(s) is only 1.

    var upload = multer({ storage: Storage }).array("imgUploader", 1); //Field name and max count

then we simply call the function. 

    exports.upload_a_pictorial = function(req, res) {
        upload(req, res, function(err) {
        // other code
        res.render( 'admin/imagesaved.html', { status: "successfully uploaded", filename: gFileName } );
       });
    };
