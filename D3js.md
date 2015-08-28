## Learning d3js

### Demos

* [d3 gallery](http://christopheviau.com/d3list/gallery.html)
* [d3js bl.ocks explorer](http://bl.ocksplorer.org/#/search/d3.select)
* [d3js weekly newsletter](https://www.dashingd3js.com/data-visualization-and-d3-newsletter)

### Give it a try

* Follow the instructions on the [d3js](http://d3js.org/) website. Make sure you add `<meta charset='utf-8'>` in your html document (as d3 uses unicode for math symbols)

### Code Examples that accompany d3js books on github

* [Interactive Data Visualization for the Web](https://github.com/alignedleft/d3-book) by alignedleft 
* [Visual Storytelling with D3](https://github.com/ritchieking/d3-book)
* [Mastering D3.js](https://github.com/pnavarrc/mastering-d3)
* [Getting Started With D3](https://github.com/mikedewar/getting_started_with_d3)
* [Developing a D3.js Edge](https://github.com/GerHobbelt/Developing-a-D3.js-Edge)

#### Running Code over a server

Most demos will use ajax to load data from some json or csv file. This requires the code to be run over a server. If you feel like overdoing it, download [Xampp](https://www.apachefriends.org/index.html) to run a server on your local machine. 

If you prefer to keep it minimal, different options. 

On any platform, if you have nodejs already installed, run `npm install http-server -g` and navigate to the demo folder and, on the command line, run `http-server`. Then open your browser and go to `http://localhost:8080`.

On OSX, if you don't have nodejs installed or are reluctant to install anything globally, run `python -m SimpleHTTPServer`. Then open your browser and go to `http://localhost:8080`.

On Unix environments, if you get tired of using the command line for each demo, create a file called server.command, make the file executable `chmod u+x server.command`, paste this content in it.

    #!/bin/bash
    cd "$(dirname "$0")"
    open http://0.0.0.0:8000/
    python -m SimpleHTTPServer

or 

    #!/bin/bash
    cd "$(dirname "$0")"
    open http://0.0.0.0:8080/
    http-server

From now on, you can simply drag that file in any demo folder and double click on it. No need to open the command line anymore. (Remember to press the reload button on the browser window that automatically opened)

On Windows, download the [windows webserver](https://github.com/GerHobbelt/Developing-a-D3.js-Edge/tree/master/webserver) provided with the sample code of developing a d3js edge. As per the instructions given "Start the application and drag index.html onto the window to have the server serve this collection."

### Get inspired by the best

(in no particular order)
* [Mike Bostock](http://bl.ocks.org/mbostock)
* [syntagmatic](http://bl.ocks.org/syntagmatic)  (parallel coordinates)
* [Jerome Cukier](http://www.jeromecukier.net/blog/category/d3/)
* [Christopher Manning](http://christophermanning.org/projects/)
* [Christophe Viau](http://christopheviau.com/d3list/gallery.html)
* [Jason Davies](https://www.jasondavies.com/) and his [blocks](http://bl.ocks.org/jasondavies) (crossfilter, geographical projections)
* [Jim Vallandingham](http://vallandingham.me/vis/)
* [Luis Carli](http://luiscarli.com/doc/projects)