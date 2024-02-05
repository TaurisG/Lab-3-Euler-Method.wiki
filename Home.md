Welcome to the Lab-3-Euler-Method wiki!
# Goal
The goal of this lab is to use the Euler Method to determine how many Uranium atoms are left after an amount of time, t.

## Background
To better understand the work done in the lab, it's best to explain what an ordinary differential equation(ODE), Taylor series expansion, and Euler method are.
An ODE is an equation where the derivative is with respect to a single variable.
Taylor Series Expansion is 

Form of the Euler  method 

## Overview
In this lab, we attempt to use the Euler Method and ODEs to describe how the number of surviving nuclei of Uranium-235

## Euler Method

```python
import numpy as np
import matplotlib.pyplot as plt

def initialize(N0,tau,tmax,dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return(t,n_nuclei)

def calculate(t,n_nuclei,dt,tau):
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau *dt
    t[i] = t[i-1] + dt
  return(t, n_nuclei)
```

## Plotting
Below is the code for the graph representing the data
```python
N0 = 100 
tau = 1
tmax = 5
dt = 0.05
t,n_nuclei = initialize(N0,tau,tmax,dt)
t,n_nuclei = calculate(t,n_nuclei,dt,tau)

plt.figure()
plt.plot(t,n_nuclei,'ks',markersize=3)
plt.title('')
plt.xlabel('')
plt.ylabel('')
# plot the analytic solution using a solid black line
tline = np.linspace(0,tmax,100)
yline = N0*np.e**(-tline/tau)
plt.plot(tline,yline,'b-',markersize = 3)
```

## Affect of Time Steps on Accuracy
```python
N0 = 100 
tau = 1
tmax = 5
dt = 0.05
t,n_n = initialize(N0,tau,tmax,dt)
t1,t11 = calculate(t,n_n,dt,tau)

# code to get number of nuclei and time for dt = 0.2 s
dt = 0.2
t,n_n = initialize(N0,tau,tmax,dt)
t2,t22 = calculate(t,n_n,dt,tau)

# code to get number of nuclei and time for dt = 0.5 s
dt = 0.5
t,n_n = initialize(N0,tau,tmax,dt)
t3,t33 = calculate(t,n_n,dt,tau)

```

Below is the code for the plot of the data above.
```python
plt.figure(figsize =(9,6))
plt.plot(t1,t11,'gs',markersize=5,label='dt = 0.05')
plt.title('Testing Time Steps(dt)')
plt.xlabel('Time')
plt.ylabel('Nuclei')

plt.plot(t2,t22,'ro',markersize=5,label='dt = 0.2')

plt.plot(t3,t33,'b^',markersize=5,label='dt = 0.5')

# Code for the analytical solution line
tline = np.linspace(0,tmax,100)
yline = N0*np.e**(-tline/tau)
plt.plot(tline,yline,'b-',markersize = 3,label='Analytical Solution')

plt.legend()
```
##
