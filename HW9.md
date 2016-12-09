Overview
---

For the final homework, choose **one** of the following mini-project ideas. The format of your resulting project should be in the form of a github repository with the following in it:

* All code and instructions for cloning your project and getting it to run. If you use external libraries, make sure you indicate how those should be installed.
* Your code should include tests that can be run to show how your system works.
* You should include a README.md file (which will show on the front page of your repo) with documentation on how your code works. You should also describe the design choices you made; evaluate how well your code accomplishes what you set out to do; discuss what you would do in the future to extend, complete, or improve your code.

Note that we are flexible on how you approach these problems and their scope, however, you must use C, C++, or Javascript/Node.js to implement your solutions *unless you are doing the Rust or Dart problems). Expect that the amount of code you write amounts to about as much as the matrix class or the JSON parser.

Problems
---

1. SECURITY: Make HW7 secure by using SSL and requiring an ssh key pair before the client can log in. Make your server available on AWS and make a README on your github repo for how to connect with it. Work with someone else doing this problem to test their clients on your server.
1. RUST: Reimplement the JSON homework (HW4) or Matrix homework (HW3) in Rust. Alternatively, implement a set of objects of similar complexity in Rust. Describe your implementation and do a comparison and contrast between Rust and C++.
1. DART: Reimplement the data server homework (HW7) in Dart. Describe your implementation and do a comparison and contrast between Dart and Javascript.
1. GPS DATA SERVER: Implement a server that allows clients save their GPS coordinates along with a timestamp. Use Sqlite with a gps_coordinates table and a clients table. Allow clients to also retrieve all their own data. Write a client in node js that runs on a cell phone and sends coordinates every minute (for example). 
1. LANGUAGE: Extend the JSON parser (in Javascript or C++) to create a simple programming language with variables and assignments of the form x = expr, x[i] = expr, or x.key = expr where expr is any expression that evaluates to a jsonable object, i is an expression that evaluates to an integer, and key is a string. Add in operators for arithmetic on numbers, concatenation of strings, taking parts or arrays (as in A[4]), and taking parts of hashes (as in x.key). Finally, add a print(expr) function that takes an expression, evaluates it, and prints it to the console. Programs should live in files and you should have a command line program that runs then. As a stretch goal, implement scopes and functions.
1. GRAPH DATABASE: Implement a graph database API in Javascript and Sqlite. A graph is a set of nodes and a set of edges. Nodes can have data associated with them. Edges connect a source node with a destination node, and can also have data associated with them. You can assume the data are always strings for now. Users of the API should be able to make a new graph, add, delete, and modify nodes and edges, and save their graphs in the database. They should be able to perform basic queries on a graph such as list all the incoming or outgoing edges, or all the nodes whose data match a given string, etc. 