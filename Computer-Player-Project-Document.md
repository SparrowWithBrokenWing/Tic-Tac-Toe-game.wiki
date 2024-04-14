# Computer Player Project

## Introduction

This project involves the development of a computer AI code library that utilizes the minimax algorithm to generate a decision tree and an analyzer to evaluate predicted moves. The analyzer is designed to choose the best move after evaluating all possible moves. The project is implemented with the goal of providing a robust and efficient tool for AI-based decision making in various applications.

### Goals

Efficiency: The library aims to provide efficient decision-making capabilities using the minimax algorithm.
Robustness: The library should be able to handle a wide range of scenarios and use cases.
Usability: The library should be user-friendly, with clear documentation and examples to assist developers in using it.
Known Issues and Future Work

During the development of the project, an issue was encountered where the decision tree was not being generated as expected. This issue could not be resolved due to time constraints and remains an area for future investigation and improvement. 

## Solution strategy
### Algorithm Choice

The project uses the minimax algorithm to generate a decision tree of possible moves. The tree is generated with a height of ((winning moves needed - 2) * 2 + 1 + 2) * 2. This was determined through analysis to be the necessary height to ensure the tree does not lose. After the tree is generated, an analyzer uses an evaluator to evaluate the nodes of the tree based on their type.

### Tree Generation

The tree generation process involves finding all possible moves surrounding the played move and considering them as potential moves. These moves are then categorized into various types such as possible move, tactical move, offensive/fork/winning move, or defensive/block fork/block winning move. A move can belong to multiple categories. The default implementation is used for tree generation as other algorithms did not yield the desired results.

### Move Evaluation

The evaluator function evaluates moves based on their categorized types. It merges the results after evaluating the next moves’ value and finally merges all to get the final value of the move.

### Performance Considerations

A method for pruning the tree was prepared to optimize the performance of the code. However, due to issues with the tree generation, this feature is currently skipped and remains an area for future improvement.

## Building Block View
### Container Diagram
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/890e580d-b9b0-49c6-9971-f5b09ec72209)

Message System: Sends updates on the game state.
Computer Player Endpoint: Receives updates from the Message System, requests the Analyzer to suggest the best move by sending the current game state, and sends the best move back to the Message System.
Analyzer: Suggests the best move when requested, based on the new game state sent by the Computer Player Endpoint.

### Component Diagram
For analyzer container:
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/78595f00-beb7-45fe-8b50-4dda066be698)

Tree: This component is responsible for generating a decision tree of possible moves. It should take the current game state as input and output a tree where each node represents a potential game state and each edge represents a move.
Categorizer: This component is responsible for categorizing each move in the decision tree. It should take a move as input and output a category for that move (e.g., possible move, tactical move, offensive/fork/winning move, or defensive/block fork/block winning move).
Evaluator: This component is responsible for evaluating the potential moves in the decision tree. It should take a move and its category as input and output a value for that move based on various factors.
Analyzer: This component uses the Tree, Categorizer, and Evaluator as dependencies to suggest the best move. It should take the current game state as input, use the Tree to generate a decision tree of possible moves, use the Categorizer to categorize each move, use the Evaluator to evaluate each move, and finally output the best move.
Code Diagram### 
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/d58639d2-22cf-49be-b0b4-93a7177d0afd)

This is an interface that defines the contract for an analyzer in your system. It declares method signatures for operations that is an an analyzer need to be able to perform. In my opinion, it’s better if analyzer could analyze even when there is no new game state, that’s mean keep return the best old suggested move or even got different move but with better improvement effect on game state.
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/9aca820e-4b7e-42b4-992e-3baad4e6cb19)

This class temporarily is only implement of Analyzer. This class requires the information of players that it will analyzed, the list of players in game, the information of the board (which include information of number of rows, columns and the needed moves to make a winning line), a tree that include in it all next possible moves(those moves from the opponent of the last play player) and a move evaluator to evaluate value of move.
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/4f7a7997-8565-4949-985a-d75665ceb196)

I have design tree like normal tree in real life. That’s mean the grower can only cuttings, prune or sowing the tree but cannot decide whether it should generate or not, or cannot control that things. The cuttings is when you want to get a branch of tree, put it on ground and continue develop without care about anything left, the prune is process when prune/remove a branch of tree and sowing like put a seed into ground to get complete new tree. Also, I considerer all played moves that tree nodes generated from is the ground, while the predicted next moves is the first branch that come out the dirt to live. 
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/b08115db-98f0-412a-8135-9393deb30d43)

The abstract tree class provide default implement which any kind of tree need to provide: The ability to be able to cuttings, to be able to prune and to be able to sowing. The only thing that require it as an abstract class is there are too many different ways for a tree to generate. That why the generate method is take care by the implement of this abstract class and other default method of this class like Cuttings, Prune and Sowing will work base on the abstract Generate method. 

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/d4bc8c55-4b03-4894-ae2e-44c210581ac4)

This class is a test class that I planned to divide and use state pattern to generate tree base on different algorithm which have the default one doesn’t work correctly right now. The most interesting of this class is how it will generate its node, which I will explain in the runtime view section. Also, this class request an categorizer is to categorized its generated node, but with tree component factory, I don’t really know. I think it is better if I design so that how node is generated can be specified from the outside. What happens if the analyzer need something special on node, like the node have implement an weird interface for analyzer be able to use? So, it is the best to let the outside figure what should be generated and let the tree decide when to generate.
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/5c2529cb-e891-4568-9cb1-869f8d3d62c1)

The move categorizer is the one that categorize any move base on position of the move(a move object always contain information of the row, column it’s played and the player who play it), the played move list and the information of the board. The categorized move information is definitely necessary, but when analyzed the game, the type of move can be base on how other moves was played which in other words, the type of move is depend on other played moves. There are a lot of implements of this class because a move could be multiple of types. Because those implements interesting is on how they works, I will explain more detail in the runtime view sections.
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/7a1d0803-47e9-4522-bf7f-921f218c3a86)

The IMoveEvaluator<Tmove> is that last core piece. I use float as value of the move, I will explain it more detail soon. Because at this point, I think the value of move is only depend on two values: the type of that move and the value of its next moves – which mean a move value can be worst if that move allow opponent to get significant advantage, so I think it is unnecessary to require more information that the information of evaluated move.

## Code Explain
The first things I want to talk is how analyzer analyze and find the best move location. But let’s take a look in my recursive lambda function in the analyze method of AnalyzerImplemetn1 class:
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/1aa9207c-c23a-4938-8eaa-baad0b7fa61f)

With the evaluator, my current design is only evaluate the value of move base on the type of move it has been categorized. Base on the categorized type, the value of move will be base on that.

The most interested point is how the future value of move is evaluated base on predicted next moves of evaluating move. The diagram doesn’t show but if the evaluating move is a predicted next move the value of evaluating move will be combine between normal value of basic move with all value from predicted next moves which calculate by sum up of 65% from basic move value (which can be changed) and 35% from sum up value of all predicted next moves and if each of predicted next moves can access to its predicted next moves too then recursive call is executed.
With tree, the most interested point is how next possible moves is predicted. There are 2 ways, but the first way isn’t test, and the second one is meeting an error that I cannot explained which lead to unexpected result when tree generate:
The default tree generate algorithm:
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/17d0d418-dd73-424c-804d-89d8b96252cd)

This algorithm just look for every surrounded moves of every played move that in number of needed moves need to complete winning line range. Using hash set to remove duplicate location, with this algorithm all possible and have some connect to other moves is listed and considered as a possible meaning move or generated moves.
And the little improved algorithm:
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/086219cd-a677-4b1c-b7b7-39a5ee00be92)

Work base on the fact that tree is generated, this algorithm add all previous possible moves to the possible meaning moves list and find all surrounded moves of last played move to add to the result list. Using this way it is faster way to find moves.
After find all possible meaning moves, tree will generated moves and categorize the generated move/node and return those moves/nodes as generate result.
With categorizer, in my opinion, those types are: possible move type, tactical move type (meaning moves), offensive move type (move near same player move), fork move type (move that open for 2 or more next winning moves in next turn), winning move type (move that complete a line with enough needed moves to complete winning line), defensive move type (move that near opponent move), block fork move type (move that in place of opponent fork move), block winning move type (move that in place of opponent winning move). The most interested point is how a move is categorized as a fork/winning/block fork/block winning move type. Those algorithm is designed in same way but have different condition to stop. This is the diagram for that:
 

