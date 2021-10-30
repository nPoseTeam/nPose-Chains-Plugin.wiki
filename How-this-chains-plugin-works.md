Overview

The chains are particles emitted from one prim (sender) and sent to another prim.  Each prim has one emitter property and thus can only send out one particle stream. However each prim can receive as many particle streams as there are prim properties to send streams.  In other words, 4 senders can send their particles to the same receiver.

Commands available:
 *  CHAINS_ADD
 *  CHAINS_CONFIG
>    *  clear
>    *  The `sender` ID to apply a set of parameters
>    *  wildcard `*` to change all chains to a different set of parameters (the look of the chains)
 *  CHAINS_REMOVE

The initial default parameters in the script.  These are set upon script reset:
- `texture=`particle texture as uuid (default value: 245ea72d-bc79-fee3-a802-8e73c0f09473 (metal chain))
- `xsize=`particle X size as float (0.03125 to 4.0) (default value: 0.07)
- `ysize=`particle Y size as float (0.03125 to 4.0) (default value: 0.07)
- `gravity=`particle gravity as float (default value: 0.03)
- `life=`particle life time as float in seconds (default value: 1.0)
- `color=` a vector which contains the `<red, green, blue>` of float values (0.0 to 1.0) (default values: 1.0)

CHANGE THE DEFAULT VALUES WITH COMMAND
The nPose Chains Plugin allows us to change some or all of the initial default parameters via command in a notecard.

Syntax:   
`CHAINS_CONFIG|sender=rcuff~texture=rope~xsize=0.05~ysize=0.05~gravity=1~color=<0.0, 0.0, 1.0>~life=2.5`