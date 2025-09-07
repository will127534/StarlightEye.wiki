# Camera Synchronization Introduction 
Many image sensors support synchronization modes so that multiple cameras can operate in phase with one another. This is especially useful for stereo rigs, scientific imaging, or high-speed captures where frame alignment is critical.

This page introduces the synchronization modes supported by the Sony IMX585 driver, explains how to configure them on Raspberry Pi, and shows real-world results.  

Note that this capability is with the latest driver [here](https://github.com/will127534/imx585-v4l2-driver) (Main branch!)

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

For image capturing, you can start either of them individually because the sensor is running at it's own clock, only when the follower starts to get the XVS signal it will try to align with it.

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

For image capturing, you will need to start the leader first because the follower sensor depends on the XVS/XHS clock signal and it will not output frame without it.

``` bash
export DISPLAY=:0;rpicam-still -r -o test_cam0.jpg -t 0 --framerate 10 --cam 0 # <--- Leader needs to start first
export DISPLAY=:0;rpicam-still -r -o test_cam1.jpg -t 0 --framerate 10 --cam 1
```

## Some additional notes
Note that from the libcamera perspective, the follower camera doesn't know what is the current clock rate that the exposure calculation requires, so even if the sensor is fully driven, you still want to keep the framerate input the same so that the auto exposure can have the correct range.  

Additionally because this is a 4K sensor, you will need to keep in mind that by default RP1 can only handles 400Mpix/s, which is about 43FPS @ 4K, so passing two 4K streams you will have to divide the ISP processing bandwidth between them. You can overclock the RP1 here: [gist](https://gist.github.com/will127534/754db4d9d3339689b83e9ab162b8b5ee)  

Moreover, you could drive the sensor directly with pulses, just note that you will need 1.8V IO voltage, RP2040 code will be posted sometime later. In the datasheet they specifically called out using the same XCLK input for synchronization, and I have left that option if you swap the R9 and R10, you can use the CLK U.FL connector to supply XCLK directly and bypass the onboard OSC, but at least in my testing I don't think that is strictly necessary. 

Lastly, I did tried to drive between the sensor model (IMX283->IMX585 or IMX585->IMX294), it isn't really working because the minimum Hsync duration is different, and in rpicam I don't think there is a way (yet) to specifically adjust horizontal timing (Hblank), because changing the framerate the driver will always change the Vertical blank and not horizontal.  


## Experimental Results

To evaluate the effect of synchronization, we captured an iPhone stopwatch screen simultaneously with two cameras (Right Leader, Left Follower) under different modes:  
No sync – each camera free-running on its own clock.  
Internal-follower – Cam1 aligns vertical sync to Cam0’s XVS.  
External – Cam1 fully driven by Cam0’s sync signals.  

The frames clearly demonstrate the difference:  
Without sync, the stopwatch digits drift between cameras (it takes some time to drift, just FYI).  
![experiment0](https://github.com/user-attachments/assets/38b5ba2a-9f2c-476e-9a4c-e22f189b2c22)  

Internal-follower improves alignment, but minor phase adjustments occur.  
![experiment1](https://github.com/user-attachments/assets/83bae427-f6cc-4fc0-9449-b2257a4a3e51)  
Here is the frame that you can see the phase adjustments at the left:  
![combined_00061](https://github.com/user-attachments/assets/058583cd-d4e9-4462-b729-6761b13778c1)  

External mode achieves the tightest lock, with frames nearly identical across sensors.  
![experiment2](https://github.com/user-attachments/assets/eca5ee19-a7d3-4d55-be06-9025213eb15c)  
![combined_00081](https://github.com/user-attachments/assets/23a2deae-a951-40b8-a6ca-23fe1b5d9980)  
