Welcome to the Bomberman-Server wiki!

As of 07.04.2016 there are two optional parameters you can specify in the command line:

Bomberman-server.jar [&lt;port&gt;] [&lt;dbtype&gt;]

1. [&lt;port&gt;] is an optional parameter. Should always be at the first place. Should be a correct integer value. Specifies the port server will start on. Default – 8080.
2. [&lt;dbtype&gt;] is an optional parameter. Should always be at the second postion. (This means you have to specidy port to alter dbtype parameter...) Can be "**production**" for standart MySQL DB, "**debug**" for self-dropping MySQL DB and "**hash**" for no external DB dependency, but very energy-dependent DB.