[1. What is the "Pokemons Game"?](https://github.com/AdiHoftman/Ex2/wiki/Pokemons-game#what-is-the-pokemons-game)

[2. Purpose](https://github.com/AdiHoftman/Ex2/wiki/Pokemons-game#purpose)

[3. Players in the game](https://github.com/AdiHoftman/Ex2/wiki/Pokemons-game#players-in-the-game)


# What is the "Pokemons Game"?

This is a game that uses the graph interface we built in the first part of the exercise.
There are agents and there are pokemons that the Agents need to catch, the pokemons are located on the edges of the graph so each of them has its own numerical value, the agents go over the edges on the graph and catch the pokemons as fast as they can before the time run out.
The game has 24 levels, each one has a unique graph or different number for the agents or the pokemons. (for example level 0 has 1 pokemon and 1 agent,
level 11 has 6 pokemons and 3 agents.) after an agent catch a pokemon there is a new pokemon on a random location over the graph.
After an agents catch an amount of pokemon he can travel faster over the map,
all agents start with speed of 1, and get as much as speed 5.



![WhatsApp Image 2020-12-19 at 20 18 54](https://user-images.githubusercontent.com/73074680/102696521-b6a78b00-4237-11eb-9b74-654a60a40fcc.jpeg)

*****************************


# Purpose 
The purpose of the "pokemons game" it to try and catch as many pokemon as u can in the limited time u get for every level.
Each pokemon the agents catch granted him an amount equals to the pokemon value and a better score to a sum amount for all the agents has catches.
The algorithm work by calculate the 2 pokemons with the most value, and between them calculate the shortest path to them with dijkstra algorithm and return the pokemon with less way to travel to him.

*****************************


# Players in the game 

![poke](https://user-images.githubusercontent.com/73074680/102710011-fb730680-42b7-11eb-90a3-43ddf1722be2.png)


![pacman1](https://user-images.githubusercontent.com/73074680/102709860-e3e74e00-42b6-11eb-850d-32426b6bacda.png) - value [0,5]

![pacman2](https://user-images.githubusercontent.com/73074680/102709894-37f23280-42b7-11eb-8900-5d6dc6201f4f.png) - value[6,10]

![pacman3](https://user-images.githubusercontent.com/73074680/102709900-3de81380-42b7-11eb-96ab-8d2e1ff8c866.png) - value [11,14]

![pacman4](https://user-images.githubusercontent.com/73074680/102709906-43ddf480-42b7-11eb-9432-1c11921170de.png) - value 15+

![pokemon1](https://user-images.githubusercontent.com/73074680/102709909-46d8e500-42b7-11eb-87a4-dfa6adc9345e.png) - our agent



