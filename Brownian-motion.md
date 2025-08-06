


```python
# Brownian motion: a random walk
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker

# Function to simulate Brownian motion
def brownian_motion(num_steps, step_size):
    # Initialize position at the origin
    position = np.zeros(2)
    positions = [position.copy()]

    # Iterate through each step
    for _ in range(num_steps):
        # Generate random displacement for each dimension
        displacement = np.random.normal(0, step_size, size=2)
        # Update position
        position += displacement
        # Store the updated position
        positions.append(position.copy())

    return np.array(positions)

# Number of steps and step size
num_steps = 10000
step_size = 0.1

# Simulate Brownian motion
positions = brownian_motion(num_steps, step_size)


# Plot the result
fig, ax = plt.subplots()
# circle = plt.Circle((0, 0), radius, color='b', fill=False, linestyle='--')
# ax.add_artist(circle)
ax.plot(positions[:, 0], positions[:, 1], 'g-', alpha=0.6, label='Brownian motion')
ax.plot(positions[0, 0], positions[0, 1], 'ro', label='Start')
ax.set_xlim([-4.1, 4.1])
ax.set_ylim([-4.1, 4.1])
ax.set_aspect('equal')


# Hide axes, ticks, and labels
ax.set_xticks([])
ax.set_yticks([])
ax.set_xticklabels([])
ax.set_yticklabels([])
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.spines['bottom'].set_visible(False)
ax.spines['left'].set_visible(False)

# Remove the legend
ax.legend().set_visible(False)

# plt.title('Brownian Motion in a square')
plt.savefig('bmotion_square.pdf',bbox_inches='tight')
plt.legend()
plt.show()
```

are we done here