Overview

The chains are particles emitted from one prim (sender) and sent to another prim (target).  Each prim has one emitter property and thus can only send out one particle stream. However each prim can receive as many particle streams as there are senders to send particles.  In other words, multiple senders can send their particles to the same target.  Also this means a single prim can be a sender as well as a target.

Requirements:
 *  Chain Point ID's must be in the Description field, not in the Name field.
 *  [nPose Chains Chat Relay](https://github.com/nPoseTeam/nPose-Chains-Plugin/blob/main/nPose%20Chains%20Chat%20Relay) _**MUST**_ be placed into a linked prim of the nPose build (separate from the root which has all other nPose scripts).
 *  Each Chain Point linked set must contain one copy of [nPose Chains Plugin](https://github.com/nPoseTeam/nPose-Chains-Plugin/blob/V0.99/nPose%20Chains%20Plugin.lslp) script.    


Commands available:
 *  [CHAINS_ADD](#chains_add)
 *  [CHAINS_CONFIG](#chains_config)
 *  [CHAINS_REMOVE](#chains_remove)

### CHAINS_ADD
The syntax is as follows:

* `CHAINS_ADD|sender_ID~target_ID[~sender_ID~target_ID[~sender_ID~target_ID[~etc...]]]|%1.KEY%`    

NOTE: The `|%1.KEY%` allows the scripts to chat directly with the AV in seat 1, rather than broadcast this command out in public and targeting every device in whisper range (10 meters).  This stops chains from being drawn to/from LM/LG devices that can hear the commands.  It also requires that AV is seated on the nPose build.    

This will map all listed senders to their intended target using the ID's of each sender prim to it's intended target prim. The sender is always listed first in a pair, followed by the target. Multiple pairs are allowed such that only one line can be used for multiple chains.

When chain props are rezzed, this script will automatically scan through each linked prim looking for ID's from the description field of prims intended to be senders and target prims in each of their scope.

[TOP](Chains-Commands-and-Syntax-Using-nPose-Props)

### CHAINS_CONFIG
The syntax is as follows:

* `CHAINS_CONFIG|sender=*[~config_param=value[~config_param=value[~etc...]]]|%1.KEY%`    
This will change parameters for all senders with one command (all chains).

* `CHAINS_CONFIG|sender=sender_ID[~config_param=value[~config_param=value[~etc...]]]|%1.KEY%`    
This will change parameters for a single sender (one chains).

* `CHAINS_CONFIG|sender=clear[~config_param=value[~config_param=value[~etc...]]]|%1.KEY%`    
This will reset all parameters back to the default parameters .


The initial default parameters in the script.  These are set upon script reset or clear command:
- `texture=`particle texture as uuid (default value: 245ea72d-bc79-fee3-a802-8e73c0f09473 (metal chain))
- `xsize=`particle X size as float (0.03125 to 4.0) (default value: 0.07)
- `ysize=`particle Y size as float (0.03125 to 4.0) (default value: 0.07)
- `gravity=`particle gravity as float (default value: 0.03)
- `life=`particle life time as float in seconds (default value: 1.0)
- `color=` a vector which contains the `<red, green, blue>` of float values (0.0 to 1.0) (default values: 1.0)

[TOP](Chains-Commands-and-Syntax-Using-nPose-Props)

### CHAINS_REMOVE
The syntax is as follows:

* `CHAINS_REMOVE|sender_ID[~sender_ID[~sender_ID[~etc...]]]|%1.KEY%`    
This will stop the chain for each sender_ID listed.

[TOP](Chains-Commands-and-Syntax-Using-nPose-Props)