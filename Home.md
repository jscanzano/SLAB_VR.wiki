
<img alt="logo" src="https://github.com/user-attachments/assets/05067e83-030c-4cae-a4a8-75a3dd6f6fa6" />

# Introduction and usage

## task and game overview

In this task, animals are trained to navigate in an open world environment to reach a target object. They're mounted on an omnidirectional treadmill such that all degrees of freedom are used and navigation in game is random access. The scenery is naturalistic to better match the statistics of natural images, and to make the visual problem hard to solve. A number of controls and visual perturbations are implemented to transiently destroy or change the visual statistic and serve experimental needs. 

The game includes several "phases" which compose the training regimen designed for mice. These include:
* Phase 0: No target object, rewards delivered at random intervals.
* Phase 1: Target object locked to straight ahead.
* Phase 2: Target object has random left/right offset but always spawns in view.
* Phases 3 onward: extensions to the task wherein the target is hidden, distractor objects are present, or both. Ask about these if you're interested.

Phase 2 is the main task. Animals are encouraged to solve each trial efficiently from an imposed time limit per trial. This clock is dynamic and slows down if the animal is stationary at the origin and if the target is visible, allowing them to rest without penalty.

The Unity game is constructed from only two scenes. In normal usage you start the game on the "title" scene, fill in the settings you want for this behavior session, then start the task which runs in the "main" scene until terminated. It also comes with a bonus "replay" scene used to reconstruct the visual stimulus using session logs. Ask about this if you're interested.

It's recommended to progressively increase the target distance from close to far within each session. On mice this is hugely beneficial not just as a training tool, but also as a "warmup" period on expert mice, even in experimental sessions. The game automates this process but the user can tweak all the relevant settings on the fly. When automated, the game simply adds a static increment to the target distance when running performance >70% for the last 15 trials. 

## basic usage

1. Open the unity project. During both training and experiments, <b>the game is played by the animals in the unity editor</b>, not in a compiled version of the game. This allows users to change task parameters on the fly, leading to better results!
2. Ensure the "title" scene is activated, then start unity with the play button.
3. Fill in the settings for this session. 

| Field | Description | Recommended range | Notes |
| --- | --- | --- | --- |
| Phase | Phase selection | 2. 0 or 1 during training | See previous section |
| COM ports | Points to arduinos | --- | See hardware section |
| Phase 0 avg reward delay (seconds) | Average interval between random rewards in phase 0 | 7 - 30 | Training detail. Ask about this if interested in using. |
| Target distance | Starting target distance for the session | 2 | During training, 1 |
| Difficulty scaling (bool) | Activate target distance scaling | On | Some training sessions, off |
| Increment | Distance increment for scaling | 0.5-1 | Some training sessions, 0.1 - 0.5 |
| Log file... | Directory where log is saved | --- | --- |

The other settings are ignored in basic usage.

4. Press "Go!" to start the game. The main scene is activated and hardware closed loop control begins.
5. Highlight the "task" object in the hierarchy and expand the "Task_control" script component to reveal variables which the user may wish to tweak on the fly. The following summarizes a subset that are most important.

| Variable name | Description | Intended to tweak? | Variable type | Recommended range | Notes |
| --- | --- | --- | --- | --- | --- |
| Rewardfreq | Same as phase 0 avg reward delay | yes | --- | --- | --- |
| Reward_amt | Base reward volume | yes | int | 1-4 | <b>Multiplies</b> base reward volume. This applies <b>before</b> bonus rewards are added. |
| Target_start_pos | Starting position of the target to be read at the next trialstart | yes, rarely | float | --- | Y is distance and the only intended tweak, as needed |
| Trial_index | Trial count | no | --- | --- | --- |
| Difficulty_increment | Same as "Increment" above. Distance to add to target. | yes | float | 0.5-1 | Some training sessions, 0.1-0.5 |
| Reward given | Cumulative reward for session | no | int | --- | <b>Use this to monitor fluid intake of the animal for that session.</b> |
| Timeout_duration | Timeout timer starting value (seconds) | yes | float | 5-8 | Start at 5 and increase for longer target distances |
| Running_performance | Running trial performance in 15 trial window. When >=0.7, target increment is applied if "scale_difficulty" is true. | no | float | --- | --- |
| Scale_difficulty | Same as "difficulty scaling" above. Whether scaling is activated. | yes | bool | --- | <b>Deactivate when desired target distance is reached, then leave off for the session.</b> |
| Session_performance | Cumulative performance for whole session | no | float | --- | --- |

6. Let the animal progress to a goal target distance, then deactivate "Scale_difficulty." The target distance will remain the same for the remainder of the session.
7. Let the animal perform. Keep them motivated and happy with strategies in "advanced usage" as desired.
8. When desired, end the session by clicking into the game preview screen, pressing "p" (pause), then "q", then stopping unity with the stop button. We like to terminate sessions when one of the following is reached: 
    1. The animal performs well and their fluid budget is reached for the day. This is what you want. 
    2. Session length exceeds an hour 
    3. An excessive amount of trials have been attempted (400-500)

Note: Use the "r" key to dispense free rewards. You must be clicked into the game preview screen for the keyboard listener to catch keystrokes.

Note: If playing the game on desktop, deactivate "ballmove" on the Mouse object and activate "mousemove". The Mouse object can now be controlled with wasd and mouse look. For more details see Hardware section.

### log file

During each session, a log file (csv, .txt) is saved with all the data needed for behavior analysis. Several event types with associated data are logged alongside precise timestamps from the system clock. After the initialization lines, here's how the data are formatted. 

| event | description | column 3 | column 4 | column 5 | column 6 | column 7 | notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| n | new trial start | trial number | --- | --- | --- | --- | --- |
| t | new target position | x position (distance) | y position (height) | z position (left/right) | x rotation | y rotation | --- |
| s | trial stimulus type | type (int) | --- | --- | --- | --- | 0=normal, 1=fog, 2=clutter, 4=contrastmod, 5=RDK |
| p | animal position | x | y | z | heading angle | --- | logged once every frame |
| l | animal lick | --- | --- | --- | --- | --- | --- |
| r | reward dispensed | reward size (int) | --- | --- | --- | --- | --- |
| u | user triggered reward | --- | --- | --- | --- | --- | --- |
| f | trial failure (end of trial) | trial number | --- | --- | --- | --- | --- |
| h | trial success (end of trial) | trial number | --- | --- | --- | --- | --- |
| B,b | blackout (start, end) | --- | --- | --- | --- | --- | --- |
| e | session end | --- | --- | --- | --- | --- | --- |


## advanced usage

Many small systems exist in the game designed to help maintain the motivation and performance of the animal throughout the session.

### reward scaling

Tweaking the reward volume over the session can be helpful in keeping animals motivated. Start sessions off with reward_scaling = 1, then when either the goal target distance is reached or you notice behavior slipping, increment this value by one. This can be repeated for larger reward amounts. We don't exceed reward_scaling = 4 for hardware reasons. (Your base reward volume for reward_scaling=1 is defined by your arduino code and the physics of your dispenser.)

### side bias management

Often animals will have a preferred side in any directional task. They'll attempt more of the hard trials on the side they like. If unmanaged, animals often will abandon attempts on their nonpreferred side altogether. This is bad for many reasons!

The game allows the allotment of "bonus rewards" as a function of target left/right position so we can increase the incentive for animals to attempt trials on their nonpreferred side. <b>Managing this is absolutely critical for uniform performance across the whole field</b>, at least for mice. This system comes with a few special variables, also located in the task_control script on the "task" object:

| Variable name | Description | Intended to tweak? | Variable type | Recommended range | Notes |
| --- | --- | --- | --- | --- | --- |
| left_bonus_threshold | Threshold to the left in z | yes | float | 0.1 - 2.5 | Higher value is more to the left |
| right_bonus_threshold | Threshold to the right in z | yes | float | 0.1 - 2.5 | Higher value is more to the right |
| bias_bonus_amount | Reward value added to reward_scaling if target z position exceeds either threshold| yes | int | 1-2 | --- |

If the target is positioned to the left of the left threshold or to the right of the right threshold, then the bias_bonus_amount is added to the reward_scaling before sending the serial command to reward hardware. Use this sparingly as it decreases the number of trials you'll get per session by increasing the reward per trial. Use it transiently to correct bias when it shows up.

To make usage clear, here's some example scenarios. 
* Animal not attempting <b>left</b> trials: left threshold 0.5-1, right threshold 10 (unengaged).
* Animal not attempting <b>right</b> trials: left threshold 10, right threshold 0.5-1.
* Animal not attempting <b>any trials that aren't straight ahead</b>: left threshold 0.5-1, right threshold 0.5-1.
* Animal performing <b>normally</b>: Both biases set to ~2.5 to encourage animal to attempt the very hard trials. Unbiased animal performance tapers off at around this offset.

### blackouts

As a control to decouple neural signals related to the stimulus from those driven by action or cognition, momentary "blackouts" setting all screens to gray can be randomly imposed on the stimulus. We use blackouts of 2 second duration for mice.

Set the "Random_blackouts_activate" bool to true to activate the blackout automation. "Blackout_duration" sets the duration of each blackout in seconds, and "Blackout_frequency" sets the average interval between blackouts. Intervals are randomly sampled from a uniform distribution with a center of Blackout_frequency and a width of approximately Blackout_frequency. In each blackout, each screen is set to the average gray value across the screen at the moment the blackout is activated.

### perturbations

The game can also randomly apply a set of visual perturbations to the stimulus. The current perturbation set includes:

<img alt="perturbs" src="https://github.com/user-attachments/assets/41f9a5d6-f80a-4fcc-ba0c-761060cf6af0" />

Automation exists in game to randomly apply the perturbations in momentary fashion like the blackouts, or applied trialwise.

#### Trialwise perturbations

To activate trialwise random selection of stimulus type, set "Stimulus_chaos" in the task object to true. All stimuli are sampled with equal probability and pseudorandomly ordered to enforce equal frequency in the session.

#### Momentary perturbations

To activate momentary random perturbations set "Chaos_blackouts" to true. For now, this function is limited to the clutter and RDK perturbations. This appends the set of potential blackouts with these perturbations using the same blackout automation described above, so the average interval is still determined by Blackout_frequency and the duration set by Blackout_duration. To control the relative probability between blackouts and each perturbation type, set the perturbation probabilities with "Blobs_blackout_prob" for clutter and "RDK_blackout_prob" for RDK. The probability of an ordinary blackout is calculated as the remainder for all options to sum to 1.

Note: when momentary perturbations are activated, new events appear in the session log to mark start and end of the new perturbations, similar to blackout events. "C" is assigned to clutter events and "G" is used for RDK events.

## Recommended training regimen 

We have an efficient and robust training protocol on this task for mice, but other animals will need their own. This section describes the coarse process of training naive mice on this task to outline the general steps, and the purpose of each, so it can be adapted to other models.

1. Phase 0 (mice: 2 sessions): No target object, rewards randomly delivered. Acclimate animal to the setup, teach them to lick, and build association between reward relay tick and reward delivery from lickport. Pass criteria: neat 100% lick performance in a session.
2. Phase 1: (mice: ~6-8 sessions): Target object straight ahead. First session, start object very close ahead such that less than a step is required for reward. Finish session without reward scaling to build association between movement in forward direction and reward. Subsequent session, start object very close but activate target distance scaling on small interval (~0.05-0.1). Mouse will progress. At this point the animal learns the true task objective and fine motor learning begins. Subsequent sessions, progressively increase the scaling interval to 0.1, then 0.2, then 0.5, etc. If mouse reaches goal distance for study (distance 5-6 for us) deactivate the scaling and let mouse continue to behave for remainder of session. Pass criteria: goal target distance reached and 70% session performance.  
3. Phase 2: (mice: 3-4 sessions): L/R offset now engaged on target. Follow same progression as previous step, but start with higher scaling interval (~0.5). Mouse masters turning manipulations on the ball. Pass criteria: goal target distance reached and 70% session performance. 

# Unity Project Overview

In Unity, scripts are attached to objects. This can make it difficult to find where specific functionality lives. To make editing easier, here's a quick description of the major objects and scripts in the project.

| Important object | Description | Important scripts | Description |
| --- | --- | --- | --- |
| task | Empty object to hold task_control script | task_control | main automation script for the game. controls trials, resets target and mouse positioning, determines target position, controls serial i/o with lickport arduino, automates blackouts and perturbations, runs trial timeout, maintains the log. If you're looking for something check here first. |
| mouse | Player object | ballmove | handles serial i/o with treadmill arduino, drives mouse movement |
|   |   | Positionlogger | sends mouse position data to task_control for logging | 
|   |   | mousemove | controls Mouse object with keyboard and mouse for development | 
| target | target object | targetbehavior | detects collision with mouse and sends "hit" message to task_control |
| cameras (child on mouse) | camera object on mouse object. each renders one screen on rig. | cameracontrol | holds function to calculate mean gray value on screen |
|   |   | customcamshader | applies contrastmod shader to camera|
|   |   | postprocess layers (not scripts) | native unity postprocessing stack. sets the stimulus to grayscale. some parameters changed for contrastmod perturbation. |
| WindZone | wind controller |  | controls stochastic wind to sway foliage |
| DebugCanvas | debugging info overlay |    | Activate during training to add helpful info to the screen|
| CamNCanvas | blackout overlay |   | Plots the gray blackouts over 3D environment | 
| fog, blobs, RDKmask | perturbation objects | various | Activate object to activate perturbation. Perturbations manage their own random seeds (via scripts) for deterministic presentation. |
| Scenemanager | empty object that persists across scenes | scenes | holds variables that cross scenes. Variables set in Title and read in main |  

Note: the game includes automation to guarantee deterministic and repeatable stimuli, including the stochastic wind, but this relies on starting the game from the "title" scene. If game is started from "main" scene repeatability is lost. This is mainly due to the WindZone object, it can't be seeded programmatically.

Fog, clutter, and RDK noise are implemented as particle fields attached to objects in the unity project. Contrast modulated is more involved and includes a custom shader and some tweaks to preprocess layer parameters on the mouse cameras. <b>See the "task control" script on the "task" object for how to activate and deactivate the perturbations programmatically.</b>

If more information is needed on how the game is constructed let us know!

# Hardware & synchrony

Here's a brief overview of all the hardware on our setup, as well as how experiments are handled, so the game can be adapted to your setup.

## Hardware

<img alt="setup" src="https://github.com/user-attachments/assets/79fd8c05-1764-49d9-91b7-0876e019c040" />

Our setup includes:
* Two optical mouse sensors placed orthogonally for reading ball velocity on all 3 dof's. 
* One Arduino for serial i/o with mouse sensors and serial i/o with Unity via USB (ballmove script on mouse object).
* Lickport for reward delivery and capacitive lick sensing (includes gavage needle, a liquid valve, and some relays)
* Second Arduino for capacitive lick sensing on lickport, triggering reward delivery, and serial i/o with Unity (task_control script on task object)
* 3 screen array, HDMI
* 2 cameras for eye and pose tracking. Send data via GigE to a dedicated separate PC from behavior PC and run on labview.   

Let us know if details or wiring diagrams are needed.

## Synchrony for experiments

Careful synchrony is critical in neuroscience experiments where millisecond precision counts. In our setup we have a third dedicated PC running a NiDAQ and labview that records several hardware signals on one master clock:
1. Galvo signals from microscope, so exact frame times are known
2. New trial TTL triggers from lickport arduino (task_control on task object sends these out at end of newtrial())
3. frame exposure TTL triggers from eye and pose cameras

In addition, we have a python script that records the stimulus screens during experiments at 60 Hz and precise frame timestamps. This runs on the behavior PC and synchronizes with everything else via the shared system clock with the behavior log timestamps.

During experiments the synchrony protocol is as follows:
1. Start master clock NiDAQ recording
2. Start microscope
3. Start eye and pose cameras
4. Start screen recording script (python)
5. Start Unity game

The process is reversed when experiments end.

## Thanks for reading!
Reach out if more details are needed!