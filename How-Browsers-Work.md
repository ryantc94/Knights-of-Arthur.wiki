# Browsers Main Functionality
* Browsers main job is to request the web resource you want from a server and then display it for you.
* Browsers display HTMl and CSS based off the specification set by **W3C Organization**.
* In the past Browsers loosely followed the specification and developed their own features, nowadays Browsers more or less conform to these specifications, reducing cross-browser compatibility issues.

# Browser High Level Architecture
![](https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/layers.png)
1. **User Interface**: everything in the browser apart from the window is UI for the browser.
2. **Browser Engine**: mediates action between UI and Rendering Engine.
3. **Rendering Engine**: responsible for displaying requested content.
4. **Networking**
5. **UI Backend**: ???
6. **JavaScript Interpreter**
7. **Data Storage**: a persistence layer, Browsers also support storage mechanisms such as localStorage, IndexedDB, WebSQL and FileSystem.
* Browsers also run multiple instances of the rendering engine, one per tab so each tab runs on a separate process.

## Rendering Engine
* Different browsers use different rendering engines, Chrome uses the **Blink** rendering engine, which is a fork of Webkit which Safari uses.

### Main Flow
![](https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/flow.png)
![](https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/webkitflow.png)
1. Rendering Engine will get the requested documents from the Networking Layer, usually done in 8Kb chunks
2. Rendering Engine parses HTML and converts the elements into a **DOM nodes** that will be part of the **'Content Tree'**
3. Rendering Engine will parse style data from both inline and external CSS. 
4. Information parsed from HTML (Content Tree) and CSS (Style Rules) will be used to generate the **'Render Tree'**
5. After Render Tree is constructed browser implements **'Layout Process'** which gives each DOM node its coordinates on the screen.
6. Then render tree is traversed and each node is painted to the screen using UI Backend Layer, this is the **Painting Process** 
* This process is gradual and the Rendering Engine will try to display content asap, it will continually build the Render Tree as more content comes from the Networking Layer.
