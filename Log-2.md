# 22/02/2017

## Summary
Added new script for base characters, this can be applied to the player or the enemies. Added a player mesh to the scene which has a camera attached to it. Used Blueprint to create the character mesh & camera.. pretty handy.

##Current State
Still in same order as previous log entry small additions & adjustments, added a mesh to the level which has a camera attached to it via spring arm (essentially a selfie stick). All of this was done using Blueprint script which was really easy to use. Added a minor change to the door, it now closes once the player steps off of it, after a predefined time. Now that a character is on screen a char controller will need to be built in order to control it.
 
    OpenTime = GetWorld()->GetTimeSeconds();    //get the time from the door opening
    if(GetWorld()->GetTimeSeconds() - OpenTime > delay){
        CloseDoor();
    }//if 

## Key Points
* Character with Camera attached
* Door now closes

## Conclusion
Blueprint makes for some quick and easy adjustments, & creation.  