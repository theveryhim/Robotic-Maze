### Overview
This notebook solves a 4×5 robotic navigation task using **Value Iteration** (both finite-horizon and infinite-horizon versions).  
The robot must reach the flower (goal, +10) while avoiding large fires (−10), a small fire (originally −2, later changed to −1), and a wall. The environment is fully deterministic.

### What Was Implemented
![Env](figures/1.png)  
1. **GridWorld class**  
   - Handles movement, rewards, walls, and pretty visualisation with icons (robot, fires, flower).  
   - Provides `plot_world()` and `plot_policy()` methods.

2. **Finite-horizon Value Iteration** (Part 2)  
   - Correctly computes v₁(s), v₂(s), v₃(s) …  
   - Verified manually for horizon = 1 (only state (2,4) has value 10).

3. **Infinite-horizon Value Iteration** (Part 3)  
   - Converges to the optimal value function V∗(s) for γ = 0.9.  
   - Extracts the optimal deterministic policy π∗.

4. **Sensitivity analysis (γ effect)**  
   - Small fire reward changed to −1.  
   - Value functions & policies compared for γ = 0.9 (long-sighted) vs γ = 0.1 (myopic).

### Key Results

#### 1. Optimal Policy (γ = 0.9, small fire = −1)
![Optimal Policy (gamma=0.9)](figures/4.png)  
*The robot safely skirts the fires and reaches the flower.*

#### 2. Optimal Policy (γ = 0.1, small fire = −1)
![Myopic Policy (gamma=0.1)](figures/5.png)  
*With low discount factor the agent is willing to step on the small fire (−1) to reach the goal faster.*

#### 3. Value Function Heatmap – γ = 0.9
![Value Function γ=0.9](figures/2.png)

#### 4. Value Function Heatmap – γ = 0.1
![Value Function γ=0.1](figures/3.png)

#### 5. Evolution of Value Function during Value Iteration (γ = 0.9)
(Iterations 1, 2, 3, 4, 10, and final)
![Value Iteration Evolution](./results/value_iteration_evolution.gif)  
