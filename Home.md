To build a graph of your dependencies you only need an apk file.  

**We need to perform the next operations to get the graph:**  
1. decompile apk to smali code
2. analyze smali code and build .js file with dependencies
3. display the graph  

**We're using the next technologies to archieve our goals:**  
1. [apktool](https://github.com/iBotPeaches/Apktool) is used to decompile apk to smali code
2. apk-dependency-graph is used to analyze smali code and build .js file with dependencies
3. html page with [d3](https://github.com/d3/d3) support (this is a js library) is used to display the graph

**Now let's understand the structure of this project:**  
1. [`lib`](https://github.com/alexzaitsev/apk-dependency-graph/tree/master/lib) folder contains `apktool' jar file
2. [`src`](https://github.com/alexzaitsev/apk-dependency-graph/tree/master/src) folder contains `apk-dependency-graph` source code, [`build`](https://github.com/alexzaitsev/apk-dependency-graph/tree/master/build) folder contains [`apk-dependency-graph`](https://github.com/alexzaitsev/apk-dependency-graph/blob/master/build/jar/apk-dependency-graph.jar) jar file
3. [`gui`](https://github.com/alexzaitsev/apk-dependency-graph/tree/master/gui) folder contains generated `analyzed.js` file, [`index.html`](https://github.com/alexzaitsev/apk-dependency-graph/blob/master/gui/index.html) to display the graph and other scripts 
4. [root](https://github.com/alexzaitsev/apk-dependency-graph) folder contains `run` scripts and [`ant`](https://github.com/alexzaitsev/apk-dependency-graph/blob/master/build.xml) build config.

_I hope that now you have better understanding of what is going on there :) Don't hesitate to create issues with bugs or questions._
##### Also we're looking for [contributors](https://github.com/alexzaitsev/apk-dependency-graph/issues?q=is%3Aissue+is%3Aopen+label%3A%22contributors+wanted%22).