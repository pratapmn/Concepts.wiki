# Generic problem solving technique
Problem is defined as an act of moving from start state to goal state
It can be solved in two ways
1. Search based solution : No previous information about solution is used
1. Knowledge based solution : Previous trained data is used to reach solution

##Search based solution
    Open{}
    Close{}
    Add S node to Open{}
    N = NIL
    while(Open not empty && GoalTest(N) is not met){
        Pick Node N from Open{} // some function to pick the optimal N simple one is pick from head
        **merge**(close{}, N)
        move{} = **moveGen**(N) // Generates all posible set of possible moves from N
        filterMoved{} = **removeVisited** ( move{}, open{}+closed{}) // This filter avoids the case of infinite loop
        parentInfoMove{} = **constructPath** (filteredMove{}) // This helps get sequence of moves get to goal
        1. **merge**(parentInfoMove{}, open{} ) // merge in front is like stack // DFS
        or  2. **merge**(open{}, parentInfoMove{} ) // merge in front is like queue // BFS
    }


##Time Complexity
 * Both BFS and DFS has complexity N
> Note: BFS every level it searches more nodes than all the previous nodes combined
	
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