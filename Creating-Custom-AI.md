To create your own AI to play in the game, you can use one of the languages below.

## Python3
1. copy the python3 folder in baseAI directory in the project [link here](https://github.com/saeidh12/razmai-server/tree/master/baseAI/python3)
2. rename the folder to the name you want to give your AI
3. edit the `commander` function in the ai.py file. This is the function that will be run by the server that expects to generate your moves.
4. move your folder to the AIs directory in the project folder so it can be recognized by the server.


## C++
1. copy the cpp folder in baseAI directory in the project [link here](https://github.com/saeidh12/razmai-server/tree/master/baseAI/cpp)
2. rename the folder to the name you want to give your AI
3. edit the `commander` function in the ai.hpp file. This is the function that will be run by the server that expects to generate your moves.
4. compile your code using: `make run` or compiler of choice.
5. move your folder to the AIs directory in the project folder so it can be recognized by the server.

**ATTENTION:**  The C++ Project uses [this](https://github.com/nlohmann/json) library for presenting the data.

## GO
1. copy the golang folder in baseAI directory in the project [link here](https://github.com/saeidh12/razmai-server/tree/master/baseAI/golang)
2. rename the folder to the name you want to give your AI
3. edit the `commander` function in the ai.go file. This is the function that will be run by the server that expects to generate your moves.
4. compile your code using: `go build -o run`
5. move your folder to the AIs directory in the project folder so it can be recognized by the server.

Feel free to add your own files and packages to the folder, but do not change the default files other than 'ai' file so it can function properly.