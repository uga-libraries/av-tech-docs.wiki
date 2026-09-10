_Software: Adobe Audition_

#Hard Limiter + Normalize
Sometimes, the audio recording will need audio cleanup. When one speaker's level is much lower than another speaker's level, we see this audio imbalance. In this case, normalizing the whole audio file/channel is not helpful. Use the hard limiter to draw down the peaks to what it appears the other levels are sitting at. Navigate to Effects > Amplitude and Compression > Hard Limiter. A good place to start might be -12db if the imbalance is not that strong. If it seems the imbalance is quite strong, perhaps start with -18 or -20db. Once you run the hard limiter, you can normalize the file to -6db to see how this improves--or balances--the levels for all speakers. Repeat the process as necessary. 

#Amplify
Sometimes, you may need to still amplify sections of the recording if you are still unable to hear a speaker. In this case, select the region that you want to amplify on the wav file. Then navigate to Effects > Amplitude and Compression > Amplify. Ensure the sliders are linked, then enter the db that you want to amplify by. Click apply and then the file will process. You may amplify noise that you want to reduce; you can follow the noise reduction steps below to manage this.

#Noise Reduction
As you process the file, you may notice you are amplifying audio noise. In this case you can find a pause in the file when no one is speaking. It does not need to be a long pause, it could be a break between speakers or a break for a breath. You are seeking to capture a noise print of the snow/static region to then reduce this noise across the whole file. Ensure the Spectral Frequency display is on--there is a graph icon in the top-left corner to toggle that display. Zoom in to the area you are going to capture. Use the mouse to select that sliver of space, from top to bottom [see photo below].

 
<img width="926" height="713" alt="Image 9-10-26 at 9 47 AM" src="https://github.com/user-attachments/assets/f7ce8c8d-96b2-4467-af20-5c50f45aa408" />

While this region is selected, navigate to Effects > Noise Reduction / Restoration > Capture Noise Print. A pop-up window may appear to confirm you want to do this, click "ok". Then, click out of the selected region to deselect so that you can edit the entire file. Then, navigate to Effects > Noise Reduction / Restoration > Noise Reduction (process). In the pop-up window, you can change the intensity of the noise reduction. Generally, if you are wanting to strongly clear the noise in the entire file, set the noise reduction percentage to 95+%. This will process, and you can then check the file and scrub through. 

Noise reduction can also be used to remove feedback issues or other disturbances through out the recording. These recurring noises can be seen in the Spectral Frequency Display and sometimes appear as horizontal lines or other markings in this display. A word of caution is that while you can remove noises, you may create digital distortion. Use with caution.

