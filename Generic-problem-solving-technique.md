# Generic problem solving technique
Problem is defined as an act of moving from start state to goal state. It can be solved in two ways
* **Search based solution** : No previous information about solution is used
* **Knowledge based solution** : Previous trained data is used to reach solution

##Example problem space
* N Queens problem
* Lion, Goat, Man, Cabbage crossing river
* Rubix Cube

##Search based solution
    Open{{}}
    Close{{}}
    Add {S, NIL} node to Open{}
    N = NIL
    while(Open not empty && GoalTest(N) is not met){
        Pick head Node {N,P} from Open{} // Here P is parent used to get solution path
        merge(close{}, {N,P}) // Mark as visited
        move{} = moveGen(N) // Generates all posible set of moves from N
        filterMoved{} = removeVisited( move{}, open{}+closed{}) // Filter ensures no infinite loop
        parentInfoMove{} = constructPath( filteredMove{}) // Records sequence of moves to get to goal
            merge( parentInfoMove{}, open{} ) // Merge at front is like stack // DFS
        or  merge( open{}, parentInfoMove{} ) // merge at back is like queue // BFS
        or  merge( sortH(parentInfoMove{}), open{} ) // sort on heuristic function H. 
                            // basically open is used as priority Queue with sorting on heuristic function H
    }


##Time Complexity
 * Both BFS and DFS has complexity N
    `Note: BFS every level it searches more nodes than all the previous nodes combined`
	
##Completness
* BFS works for infinite graph and finite graph
* DFS works only for finite graphs but for the case of infinite graph it just goes off into one direction and never return

##Quality of solution
* BFS scores heavily. It alwasys gived shortest path
* DFS give solution but might not be the shortest path
	
##Size of open list
* BFS list grows exponentially
* DFS list grows linearly

##Size of closed list (aka Visited list)
* BFS and DFS has same size