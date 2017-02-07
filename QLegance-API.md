Welcome to the QLegance wiki!

#Setting up your HTML

  QLegance comes prepacked with some nifty prepopulating features. Directly in your HTML you can assign your graphql server(best practice is the body tag) as well as types and their fields you would like to render. To output a list of a type the attribute "ql-list" should be set on an element. To output a single entry of a type the attribute "ql-type" should be set on the element. In both instances call the appropriate graphql method separated by a pipe("|") to make the query.

    <body ql-server="http://localhost:3000/graphql">
      <h1>Example of User Output</h1>
      <div ql-list="user | getUsers()">
         <span ql-field="name"></span>
         <span ql-field="email"></span>
      </div>
    </body>

  Using QLegance this way will replicate the given HTML template for the number of entries in the user type that is returned. 



#QLegance Methods

**QL.initializer( [server] )**

server(optional) - A string representing the grahphql server to which you intend to send queries.

  The initializer method must be run for your QLegance appication to work properly. The method will take care of prepopulation as well as the building of your custom graphql query methods. 

    QL.initializer("http://localhost:3000/graphql");

**QL.setServer( [server] )**

server(optional) - A string representing the grahphql server to which you intend to send queries.

  setServer should be used as an alternative to providing your server through html or to set the server before the initializer.
    
    const server = "http://localhost:3000/graphql";
    QL.setServer(server); 

**QL.getServer()**
  getServer will return the graphql server you are currently set to.

    let myServer = QL.getServer(); 

**QL( selector )**

selector - A string representing a valid css selector.

The QL selector function returns a wrapper object with methods that will target your unique graphql schema.
    
    let ageInput = querySelector('#ageInput');

    let users = QL('#usersDisplay');
    users.query('getUsersByAge', {age: ageInput.value}, ['name', 'age', 'email'])
       .then((result) => { 
          console.log(result);
        )};
    
The wrapper object comes with two methods designed to communicate with your graphql server: query, and mutate. These methods accept three arguments and return a promise.

**QL( selector ).query( method, [args], returnValues)**
