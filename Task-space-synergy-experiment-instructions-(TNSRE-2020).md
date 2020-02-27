## Application requirements
- VRProEP Version: 0.4. Tag Link: https://github.com/Rigaro/VRProEP/releases/tag/0.4
- Unity Version: 2018.3.8f1  


Note: Also runs in version 0.5.2, with the option to use the Myoband. Disabled in versions 0.6.x due to functional platform changes. Expected to be upgraded for version 0.7.

## Turning the VR Headset on
It is important to follow this sequence otherwise measurements will not match the location where sensors are placed.
1. Make sure the VIVE Box and 2 Lighthouses are turned on.
2. Launch SteamVR and wait until the Headset and 2 Lighthouse icons turn green.
3. Turn the lower arm motion Tracker on (only for able-bodied case).
4. Turn the residual limb (upper arm) motion Tracker on.
5. Turn the shoulder motion Tracker on.
6. Turn the upper-body motion Tracker on.
7. Turn one Controller on.

## Starting Experiment
1. Launch application (.exe or through Unity Editor).
2. Select "Experiment Mode".
3. Go to User Settings and create or select a user.
4. Select the Avatar type (only able-bodied subjects supported as of V0.4).
   - Able-bodied for AB case.
   - Transhumeral for EP, TS, JS cases.
5. Optional: Sensor options. When using EMG interface (EP case) an EMG sensors needs to be added in this option.
6. Select experiment: Task-space synergy experiment.
7. Select mode.