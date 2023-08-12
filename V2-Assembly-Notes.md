When assembling a V2 card, the first you will have to do is make a few decisions:

### Step-up Regulator
There are three ways to create the SID auxiliary voltage in V2:
1. The same TL497-based circuit used in V1: well, with R8 = 3.3 Ω, C15 = 100pF and L1 = 100uH it worked pretty well after all, didn't it? If you decide to go on this way, just close JP3 on the back of the board and do NOT mount U6. **Be careful with R9** as usual: R9 = 11k for MOS 6581 and R9 = 7.87k for MOS 8580.
2. One of those MT3608-based DC-DC step-up modules that can be bought on Chinese portals: this is a good choice because the switching frequency of said modules is way higher than the TL497's, they are cheeeeap and they will save you from soldering quite a few components. In fact if you go this way, you must avoid installing the following components: U5, U6, C15, C16, C17, C18, C19, L1, R8, R9, R10. Just solder your module inside the dashed box on the right area of the board, making sure to match the orientation (see the back of the board) and close JP3 on the back of the board.

   Note that **you must calibrate the output voltage before plugging in your SID or you will break it!** The procedure is as follows:
   - Mount all the components on your board EXCEPT the SID.
   - Plug the board into your computer and turn it on.
   - Take a multimeter, put it into voltage mode and put the black probe on the CENTRAL hole of U6 and the red one on one of its other holes.
   - Turn the screw on the step-up module until you read either 12V for MOS 6581 or 9V for MOS 8580. Try to get as close as possible.
   - Power off the computer, wait 30 seconds, power it back on and measure again, correcting in case.
   - If you have the possibility, drop a drop (!) of some threadlocking liquid on the screw so that it will never move again. If it moves in the wrong direction, it can kill your SID!
   - Plug your SID, turn on the machine and measure again.
   - Enjoy!

   I know it's cumbersome but it only needs to be done once.
