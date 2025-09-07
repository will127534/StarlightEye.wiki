# Camera Synchronization Introduction 
Many image sensors support synchronization modes so that multiple cameras can operate in phase with one another. This is especially useful for stereo rigs, scientific imaging, or high-speed captures where frame alignment is critical.

This page introduces the synchronization modes supported by the Sony IMX585 driver, explains how to configure them on Raspberry Pi, and shows real-world results.

## Synchronization Modes
The driver exposes three sync modes, selectable via dtoverlay parameters:
| Mode                  | Description |
|-----------------------|-------------|
| **internal-leader** (default) | Sensor runs from its own internal clock and outputs both `XVS` (vertical sync) and `XHS` (horizontal sync). Other cameras can lock onto these signals. |
| **internal-follower** | Sensor still uses its own clock, but takes in an external `XVS` signal. It aligns vertical sync to this input by adding or subtracting a horizontal sync pulse. |
| **external**          | Sensor clock and timing are fully driven by external `XVS` and `XHS` signals. Both syncs are inputs, no outputs are generated. |

## Raspberry Pi Usage

On Raspberry Pi OS, synchronization is set up through overlays at boot time (`/boot/firmware/config.txt`).  

### Example 1: Leader + Internal-Follower
Cam0 is the leader, Cam1 follows using XVS input while still clocking internally:
```
dtoverlay=imx585,cam0
dtoverlay=imx585,sync-mode=internal-follower
```
For hardware connection, connect the XVS together like the following with U.FL coax cable jumper:
![_DSC9875](https://github.com/user-attachments/assets/892dc131-8004-4d68-9ca0-5176496c12a6)


### Example 2: Leader + External
Cam0 is the leader, Cam1 is fully externally driven:
```
dtoverlay=imx585,cam0
dtoverlay=imx585,sync-mode=external
```
For hardware connection, connect both XVS and XVS together like the following with U.FL coax cable jumper:
![_DSC9887](https://github.com/user-attachments/assets/417b19be-b280-450e-8ff7-4d7686c1d849)

Additionally, you will also need to short the jumper on the board that labels follower:
![_DSC9890](https://github.com/user-attachments/assets/e76e3d91-d540-4613-ba89-6f8e0d2db39c)

Note that for v1.7 board, please short the JP3:
![_DSC9891](https://github.com/user-attachments/assets/aeea87ae-5cb0-4eb2-b686-45ce0613604b)


## Experimental Results

To evaluate the effect of synchronization, we captured an iPhone stopwatch screen simultaneously with two cameras under different modes:  
No sync – each camera free-running on its own clock.  
Internal-follower – Cam1 aligns vertical sync to Cam0’s XVS.  
External – Cam1 fully driven by Cam0’s sync signals.  
follower will in at the bottom of the image.  

The frames clearly demonstrate the difference:  
Without sync, the stopwatch digits drift between cameras (it takes some time to drift, just FYI).  
![experiment0](https://github.com/user-attachments/assets/38b5ba2a-9f2c-476e-9a4c-e22f189b2c22)  

Internal-follower improves alignment, but minor phase adjustments occur.  
![experiment1](https://github.com/user-attachments/assets/83bae427-f6cc-4fc0-9449-b2257a4a3e51)  
Here is the frame that you can see the phase adjustments at the bottom:  
![combined_00061](https://github.com/user-attachments/assets/72c51374-0ce5-45cf-9125-6957b44e9914)  

External mode achieves the tightest lock, with frames nearly identical across sensors.  
![experiment2](https://github.com/user-attachments/assets/eca5ee19-a7d3-4d55-be06-9025213eb15c)  
![combined_00081](https://github.com/user-attachments/assets/ce11adf5-5ec8-4142-bf46-21c13ebc6350)  
