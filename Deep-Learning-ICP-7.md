# Deep Learning ICP 7
### Author
Paras Maharjan

### Introduction

For this ICP we are using the deep reinforcement learning to train our model to play a game. 

### Objectives

* To get basic knowledge of Keras framework for TensorFlow
* Implement model for Deep Reinforcement learning

### Workflow

_**Problem 1**_

OpenAI Gym is the simple game simulator for learning deep reinforcement learning. We are using CartPole-v1 and MountainCar-v0 games for our ICP.

First we import the library function numpy, TensorFlow, keras, gym and collection.

```
import random
import gym
import numpy as np
from collections import deque
from keras.models import Sequential
from keras.layers import Dense
from keras.optimizers import Adam
```

We then create an environment for our game:

```
env = gym.make('CartPole-v1')
state_size = env.observation_space.shape[0]
action_size = env.action_space.n
```

Then we create instance of the Deep Q-Network(DQN) and hyperparameters as:

```
agent = DQNAgent(state_size, action_size)
```

```
self.state_size = state_size
self.action_size = action_size
self.memory = deque(maxlen=2000)
self.gamma = 0.95    # discount rate
self.epsilon = 1.0  # exploration rate
self.epsilon_min = 0.01
self.epsilon_decay = 0.995
self.learning_rate = 0.001
self.model = self._build_model()
```

We used keras to implement basic neural network of DQN model.

```
model = Sequential()
model.add(Dense(24, input_dim=self.state_size, activation='relu'))
model.add(Dense(24, activation='relu'))
model.add(Dense(self.action_size, activation='linear'))
model.compile(loss='mse',optimizer=Adam(lr=self.learning_rate))
```

In order to train our model we use `fit()` method that takes the input from gym - `state`, `action`, `reward`, etc.

```
next_state, reward, done, info = env.step(action)
```

```
model.fit(state, reward_value, epochs=1, verbose=0)
prediction = model.predict(state)
```

In DQN loss function is taken as:

```
target = reward + gamma * np.amax(model.predict(next_state))
```

If we do not compensate target as above it will disable the DQN agent and the reward is directly related to score as:

```
target = reward
``` 

**Output**

The final output of the program is shown in the figure below:

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_ICP7/Screenshot/DL_ICP7-2.JPG)

figure1: Model with DQN 

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_ICP7/Screenshot/DL_ICP7-1.JPG)

figure2: Model without DQN

_**Problem 2**_

Similar to CartPole game we changed our environment to MountainCar and observer the result.

```
env = gym.make('CartPole-v1')
```

**Output**

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_ICP7/Screenshot/DL_ICP7-3.JPG)

Figure3: Score for MountainCar-v0

### Conclusion

From above result we observed that with DQN the score is significantly increasing and hence making our model stable. But without DQN the model finds hard to increase the score hence the model is not playing the game well. 

For MountainCar the scores are not changing but the error is decreasing for each iteration and system is performing well.
