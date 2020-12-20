This part contains the following files:
## JPanel and JFrame classes:
- StartPanel.java : extend JPanel and implements ActionListener, a gui start screen to enter user id and level number.
- MyFrame.java : extends JFrame, a gui that show the course of the game.
## location in frame- used to calculate how to draw the grap, agents and pokemons to the screen.
- Point3D.java
- Range.java
- Range2D.java
- Range2Range.java
## logical class for the game
- CL_Agent.java : represntation of an agent in the game
- CL_Pokemon.java : represntation of a pokemon in the game
- Arena.java : This class represents a multi Agents Arena which move on a graph and grabs Pokemons. allows opertion on pokemon and agents, such as:
  * converting the Json information about pokemons and agents to lists of classes CL_Agent and CL_Pokemon,
  * return which edge pokemon is on according to it's location.
  * convert the world of the graph to the places each component is on the frame and so on.  
- GameAlgo.java : contains the algorithms-  how to move the agents.
- GameInfo.java : simple class contains the information on the game resived as a Json String.
- Id_Level.java : contains the 2 variable eccepted from the use- the level and the user id.
- Ex2.java : the controler. Connect between the graphical interfaces and the logical algorithems. Accept the information from the user and run the game.



#### The start panel:
![](https://github.com/mor234/Ex2/blob/main/images/startPage.png)


