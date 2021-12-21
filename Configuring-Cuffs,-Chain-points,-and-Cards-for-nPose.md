These props are NOT Lockmeister/Lockguard compliant. However the builder is able to use any and all of the ID's used in LM/LG systems as well as any custom/new ID's as long as they are unique to the build.
Find all the LM/LG ID's at the following links:    
http://wiki.secondlife.com/wiki/LSL_Protocol/LockMeister_System    
https://web.archive.org/web/20130224185823/http://lslwiki.net/lslwiki/wakka.php?wakka=exchangeLockGuardItem

What are these ID's?  They are tried and proven labels used in these two so called standards for naming sender prims and target prims.
How are these ID's used by nPose?  Most cuffs will have multiple chain points to use.  Each of these prims can be labeled with a unique ID such that the chains script can identify the chain-points.    
**nPose will look at each prims' description field and map this chain-points' ID, the link number, and the key of this prim.  Always place the unique ID in the description field of the chain-point.**    

**(NOTE: This is different from most every currently existing cuffs in Second Life.  This has been done because some chain-points are single prim builds, thus the name of the single prim may not fit ID's from the LM/LG standards.  nPose reserves the name of the prim and uses the description field for this reason.)**

### Setting up Chain-points
This is best shown in a youtube video.  The link is for this video is here:  https://www.youtube.com/watch?v=prbNQuUkHDk

### Setting up nPose cards to run the chains
Video covering a practical application of chains: https://www.youtube.com/watch?v=bOYu9BWlGBo    

This one is best suited for text documentation as it'll be easier to copy the actual card lines from here and to paste into your build.    

We have three basic functions to work with chains (stop, start, and also configure).  First let me stipulate that the sender prim is key to everything we do.  The particle emitter of the sender prim is what draws any chain and the sender prim needs to be configured such that the emitter in that sender prim has the information it needs.  And the sender prim needs to know if particles need to be stopped (the sender starts the particles and as well, the sender stops the particles).    

NOTE:  _Always add three `PLUGINCOMMAND` lines in the .init card so that the commands below can be used in SET cards:    
`PLUGINCOMMAND|CHAINS_ADD|2732`    
`PLUGINCOMMAND|CHAINS_REMOVE|2733`    
`PLUGINCOMMAND|CHAINS_CONFIG|2734`_    

## CHAINS_ADD
As seen here to see the syntax as to how this command should be handled:  [CHAINS_ADD](Chains-Commands-and-Syntax-Using-nPose-Props#chains_add).  Here is an example of a nPose card to handle adding chains:

1)  Be sure to rez all the cuffs and chain-point rings that will be needed.  I'll not cover this here as rezzing props are covered in many places.
2)  Issue the tempattach commands for each of the cuffs.  I'll also not cover the tempattach commands as this is also covered in many places.
3)  Issue the command to draw all the chains. Write the following line in your nPose card:    
`CHAINS_ADD|rcuff~urring~lcuff~ulring` ... and so on.

In this case two chains will be drawn.  The sender is listed first for each of the pairs and the target is always listed second in each of the pairs.  Thus rcuff and lcuff are the two sender ID's which will point to the prims to send the chains, urring and ulring are the target rings for our chains (the ending points of the particles).  Please note that the two target ID's are made up and supported by this nPose plugin.  Also note that the use of PROP_DO is required because the cuffs and the rings are props. 

## CHAINS_REMOVE
This command was added to create a break in the chains for things such as a change in the pose which would create the need for moving chains to a different chain point.  It doesn't need to be used but can make such changes look better.  Find the syntax here:  [CHAINS_REMOVE](Chains-Commands-and-Syntax-Using-nPose-Props#chains_remove).    

## AN EXAMPLE nPose CARD CONTENTS
To bring all this together, a typical nPose card might contain the following:    
`CHAINS_REMOVE|rcuff~lcuff~rlcuff~llcuff~rightwrist`    

`CHAINS_CONFIG|sender=*~texture=245ea72d-bc79-fee3-a802-8e73c0f09473~xsize=0.1~ysize=0.1~gravity=6.0~life=2.0`
`CHAINS_CONFIG|sender=rightwrist~color=<1.0, 0.0, 0.0>`
`CHAINS_CONFIG|sender=rcuff~color=<0.0, 0.0, 1.0>`
`CHAINS_CONFIG|sender=lcuff~color=<1.0, 1.0, 0.0>`
`CHAINS_CONFIG|sender=llcuff~color=<1.0, 0.0, 1.0>`
`CHAINS_CONFIG|sender=rlcuff~color=<1.0, 1.0, 1.0>`    

`CHAINS_ADD|rcuff~Ring_RW~lcuff~Ring_LW~rlcuff~Ring_RL~llcuff~Ring_LL~rightwrist~leftwrist`    

In this example the first thing done is to remove any existing chains.     
Next a config command is done to set some things that are desired to be common to all chains.     
The next 5 lines are used to set a different color for each of the 5 chains.     
And to finish, the line to re-draw the 5 chains.

