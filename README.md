# CS-370-Portfolio
Portfolio for CS 370 Current and Emerging Trends in Computer Science

Project Two: Pirate Intelligent Agent

For Project Two, I worked on a pirate intelligent agent that had to learn how to move through a maze and reach the treasure. The main goal was to use deep Q-learning so the pirate could learn the best path based on its previous experiences instead of having the correct path directly programmed for it.

A good amount of starter code was already provided for this project. I was given the TreasureMaze class, which handled the maze environment, the pirate's movement, rewards, valid actions, and whether the pirate won or lost. I was also given the GameExperience class, which stored previous experiences so they could be used again during training. The neural network structure and other supporting parts of the Jupyter Notebook were also provided.

The main part I created was the Q-training algorithm inside the qtrain() function. I had to make the pirate start from random open locations in the maze, observe its current state, determine which moves were valid, and then decide whether to explore a random move or use the neural network to choose what it believed was the best move. After each action, I stored the previous state, action, reward, new state, and game status in experience replay so the model could continue learning from earlier attempts.

I also worked with the exploration rate so that the pirate explored more while it was learning and relied more on what it had learned as its performance improved. I used a target network that was updated periodically to help make the training more stable. During my final training run, the pirate eventually reached a 100% win rate and was able to successfully navigate from valid starting locations to the treasure. Seeing it go from making random choices to consistently finding the treasure was probably the part that made reinforcement learning make the most sense to me.

What Do Computer Scientists Do and Why Does It Matter?

To me, computer scientists use technology and problem-solving skills to figure out better ways to solve problems. That can mean creating software, working with artificial intelligence, analyzing data, designing algorithms, or finding ways to make existing systems more efficient. I think the important part is that computer science is not just about writing code. The code is really the tool being used to solve a larger problem.

This course especially showed me that computer scientists can create systems that learn and improve instead of programming every possible decision ahead of time. With the pirate agent, I did not manually tell it every move it needed to make. Instead, I created the training process and reward system that allowed it to learn from its decisions. That matters because similar ideas can be used for much larger real-world problems where there may be too many possibilities for a programmer to manually account for every situation.

How I Approach Problems as a Computer Scientist

One thing I have learned about myself is that I do better when I break a large problem into smaller pieces instead of trying to understand everything at once. With this project, I first looked at what the starter code was already doing before changing anything. I looked at the maze environment, the possible actions, how rewards worked, and how experiences were being stored. Once I understood those pieces better, it was easier for me to understand what needed to happen inside the training loop.

I also learned that testing and troubleshooting are a huge part of the process. Sometimes the code can run without giving the result I expected, so I have to look at the output, change something, test it again, and compare the results. I did a lot of that throughout this course. Instead of assuming that something is correct because the code runs, I try to check whether the actual behavior matches the goal.

My Ethical Responsibilities

I think computer scientists have a responsibility to think about the people who are eventually going to use the systems they create. A program should not only work; it should also be safe, reliable, fair, and respectful of the user's information. This becomes even more important with artificial intelligence because an AI system can make decisions based on the data and rules it has been given.

I also have a responsibility to the organization I am working for. That means being honest about what a system can and cannot do, protecting data, testing my work carefully, and not hiding known problems just to finish something faster. If an AI system is making decisions that affect people, I think developers should pay attention to bias, privacy, security, and unintended results. Overall, this course helped me see that building intelligent systems involves more than getting an algorithm to work. I also have to think about the impact that technology can have once people actually start using it.
