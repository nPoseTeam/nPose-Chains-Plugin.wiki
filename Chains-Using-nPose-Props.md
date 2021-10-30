Overview

The chains are particles emitted from one prim (sender) and sent to another prim (target).  Each prim has one emitter property and thus can only send out one particle stream. However each prim can receive as many particle streams as there are prim properties to send streams.  In other words, multiple senders can send their particles to the same receiver.  Also this means a single prim can be a sender as well as a target.

Commands available:
 *  [CHAINS_ADD](#chains_add)
 *  [CHAINS_CONFIG](#chains_config)
>    *  clear
>    *  The `sender_ID` to apply a set of parameters
>    *  The wildcard `*` can be used to change all chains to the same different set of parameters (the look of the chains)
 *  [CHAINS_REMOVE](#chains_remove)

### CHAINS_ADD
The syntax is as follows:

* `CHAINS_ADD|sender_ID~target_ID[~sender_ID~target_ID[~sender_ID~target_ID[~etc...]]]`
This will map all listed senders to their intended target using the ID's (description field of each sender prim to it's intended target prim. The sender is always listed first in a pair, followed by the target. Multiple pairs are allowed such that only one line can be used for multiple chains.

[TOP](Chains-Using-nPose-Props)

### CHAINS_CONFIG
The syntax is as follows:

* `CHAINS_CONFIG|sender=*[~config_param=value[~config_param=value[~etc...]]]`
This will change params for all senders with one command (all chains).
* `CHAINS_CONFIG|sender=sender_ID[~config_param=value[~config_param=value[~etc...]]]`
This will change params for a single sender (one chains).
* `CHAINS_CONFIG|sender=clear[~config_param=value[~config_param=value[~etc...]]]`
This will reset all params back to the default params.


The initial default parameters in the script.  These are set upon script reset or clear command:
- `texture=`particle texture as uuid (default value: 245ea72d-bc79-fee3-a802-8e73c0f09473 (metal chain))
- `xsize=`particle X size as float (0.03125 to 4.0) (default value: 0.07)
- `ysize=`particle Y size as float (0.03125 to 4.0) (default value: 0.07)
- `gravity=`particle gravity as float (default value: 0.03)
- `life=`particle life time as float in seconds (default value: 1.0)
- `color=` a vector which contains the `<red, green, blue>` of float values (0.0 to 1.0) (default values: 1.0)

[TOP](Chains-Using-nPose-Props)

### CHAINS_REMOVE
The syntax is as follows:

* `CHAINS_REMOVE|sender_ID[~sender_ID[~sender_ID[~etc...]]]`
This will stop the chain for each sender_ID listed.

[TOP](Chains-Using-nPose-Props)