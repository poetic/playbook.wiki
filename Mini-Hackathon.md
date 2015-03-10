Poetic Mini Hackathon is when we meet as a team after work to work and solve specific problems. Snacks and beer will be provided. The hackathon will start after work and go until people are ready to leave.

The topics for this week are:

## Design

**Objective**: TBA by Dalia

**Goal**: 


## Front End

**Objective**: Work on mobile transition library

**Goal**: Understand how transitions work with liquid fire so we can leverage it to make our own custom transitions lib. 

1. Understand how Ember Addons work
2. Make transition similar to UINav from iOS
3. Make transition for modal
4. Any other transition that we could use

**Resources**:

1. [liquid-fire] (https://github.com/ef4/liquid-fire)
2. [Animate lib] (http://daneden.github.io/animate.css/)

**Result**:
We successfully created a custom animation using liquid-fire's custom animations api to simulate iOS's UINav transitions. Success!

## Back End

### 2013 March 3
**Objective**: Help build an ember adaptor that handles offline first and syncing when the device has connection.

**Goal**: Let's implement the ```findQuery``` method in the ember-cli-sync-adapter!

1. Make it work online.
2. Make it work offline when connection is bad.
3. Make sure when we have new data in online mode, the data in local database(for now we use localforage) will be updated.

**Resources**:
1. [ember-cli-sync-adapter] (https://github.com/poetic/ember-cli-sync-adapter#resources)

**Result**:
We decided to drop this project and start a new one, since we think extending ember data store is a better idea to do the syncing.

### 2013 March 10

**Objective**: Build an ember store that handles offline first and syncing when the device has connection.

**Goal**: 

1. Make findById work offline. 
2. Discuss how do we do the syncing, how to manage the queue of jobs.

**Resources**
1. [ember-ice-sync](https://github.com/Chun-Yang/ember-ice-sync)

**Second Objective**: 

TBA