# Future Ideas

This page contains a list of potential project ideas that we are keen to develop during Google Summer of Code 2012.
We are always also interested in hearing any ideas for additional relevant ninja-related projects (although remember that to qualify for receiving GSoC funding from Google your project deliverables need to fit in to GSoC's 3-month project timescales!). If you have a suitable and interesting project, we'll always try and find the right resources to mentor it and support you. Please note - even if you aren't an eligible GSoC student, we are also always looking for general volunteers who are enthusiastic and interested in getting involved with NINJA-IDE.

For further questions or doubts, you can always find us in our IRC Channel: [#ninja-ide](http://webchat.freenode.net/?nick=Ninja.&channels=ninja-ide&uio=OT10cnVlJjExPTIzNg6b) (at Freenode) or through our [mailing list](http://groups.google.com/group/ninja-ide/topics)

**Required Skills:**

* Python.
* PyQt.
* And for the projects below, you will need different skills depending on the project (for example, if you want to be involved in the Web Frameworks project working with web2py, you will need to know about web2py).

## Project Ideas

### Graphical Debugger:
Provide a way to debug Python projects, with the possibility to set breakpoints, check variables status, interact and change the values of the program variables during debug to test different situations and collect data that will help the developers to enhance their software. All of this combined with an intuitive UI that will help in the understanding of the tool.

### Profiler:
Build a tool to allow developers to measure, for example, the usage of memory, the usage of particular instructions, or frequency and duration of function calls, in order to provide relevant information that will help in improving the program performance and allow all kinds of optimizations.

### Refactoring:
We would like to create a really awesome refactoring tool for Python, the dynamic nature of Python sometimes makes it harder to achieve some functionalities, but as we prove with NINJA-IDE, you can always find some ways to obtain the necessary information to make this kind of feature to work with Python.
Here you can find some of the features that we want to implement in NINJA-IDE refactoring tool: [Refactorings](http://martinfowler.com/refactoring/catalog/index.html)

### Web Frameworks Plugins:
We have already some contributors working in a Django Plugin for NINJA-IDE, but as you know, there are several Web Frameworks for Python out there and we would like to take care of all of them, so if you happen to work/use with Web2py, Google App Engine, or any other framework, this is your opportunity to contribute with NINJA-IDE and also develop a tool that will help you to make your everyday work easier!

### UI Designer:
Many people in the community have requested a UI Designer integrated with the IDE, and we would like to achieve this goal in order to provide a really complete software for the development of desktop application with graphical user interface. NINJA-IDE uses the Qt Framework for its UI, and we would like to explore the possibility of integrating the Qt Designer into NINJA-IDE or build some kind of generic ui designer if necessary.

### QSS Designer:
This is a really interesting project, because it will allow the users of this tool to build beautiful and eye candy applications without the need to learn every Widget properties or stuff like that, but instead, to shape the colors, borders and characteristics of these objects in a really graphical way and obtain the Qt Style Sheet code resulting from that operations.

### Project Diagram:
The idea behind this tool, is to provide a graphical representation of the project as a whole, and be able to zoom in and zoom out into the modules, to have a general perspective of the project and be able to interact which every part as if you were manipulating blocks to construct your software. Obviously this feature will need to provide some cool navigation features and make the manipulation operations to be as intuitive and user friendly as they can.

### Game Development Integration:
The game development in Python is also an important part of this language, so it's in our wishes to provide support and several features that will help to any Python game developers to build their programs with as much as help as we can provide, being able to code and tests the software in the IDE and see the results of the changes that they made being reflected in the running code.

### PyPi integration:
We would like to provide some kind of integration with PyPi from the IDE itself, so the users can browse and install the necessary libs while they code their software, having the chance to later create the setup.py file automatically with the necessary dependencies and being able to deploy their software to the Python Package Index.

### Versioning Tools:
As any important IDE, the versioning tools are a really important part of any developer everyday work, and we would like to enhance the support in that area, providing new plugins for those revision control tools that we don't currently support, and to extend the features of the ones that we already have.

### Write Test for NINJA-IDE:
We have started to write unit test to be able to test the application and ensure that future changes won't affect the current funcionality, but NINJA-IDE has many lines of code and we are just starting with this. So, if you want to learn about testing, or you are happy knowing that your help will provide a way to check the sanity of new features, this is something that you will be happy to be involved!