# GridWorld-Qlearning
Q-learning based grid world treasure hunt game for CDS524 assignment

Game Rules

8x8 grid, agent starts at (0,0) (top-left).
Goal: collect all 4 treasures (gold squares with numbers) without stepping into traps (red squares with 'T').
Moves: Up/Down/Left/Right. Out-of-bounds moves keep you in place.
Each step: -0.1 reward. Treasure: +10. Trap: -5 and game ends.
Episode ends when all treasures collected or trap stepped on.
How to Run

Run the cell below to define all classes and functions.
Run q_table, env = train(episodes=2500) to train the agent. Training will print progress every 200 episodes and show learning curves at the end.
Run demo(q_table, env, delay=1.0) to watch the trained agent play. Adjust delay to change speed.
Note: The agent uses tabular Q-learning with state = (position index) * (2^num_treasures) + treasure_mask.
