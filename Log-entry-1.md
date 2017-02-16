Welcome to the firstCppGame wiki!

# Development log - 15/02/2017

## Summary
Unreal engine project has now been created and project started. Currently building prototype that will test numerous functions, that will be present in the final project.

## Current state
I have successfully started my first CPP & UE4 project, this project contains a map or level which will be a small prototype to test the core functionality of the desired final project. I hope to incorporate multiple different events for puzzles, combat, item interaction, environment interaction, player movement, a simple enemy AI that will track and attack the player, as well as other smaller features.

In the projects current state I have successfully added a class DoorControl.cpp which allows a player to manipulate a door. The play steps onto a pressure plate which opens a door. I will soon add functionality which will see the door shut once the player steps off said pressure plate. This would mean the player will be required to place an object on the pressure plate to keep the door open. I also hope to add a direct interaction with the door that will allow the player to try open the door by pressing a key, which will return a message to player informing them that it is locked.

    void UDoorControl::OpenDoor() {
        //Open the door... need to find the owner first (the door itself)
        AActor* Owner = GetOwner();
        //next set the rotation using FRotator.
        Owner->SetActorRotation(FRotator(0.f, 125.f, 0.f));
    }//open door

    // if the trigger (the player) steps into the trigger volume area make something happen..
	if (PressurePlate->IsOverlappingActor(TheTrigger)) {
		OpenDoor();	//call the open door function...
    }//if

## Key points
* Small room built which is traversal.
* Successfully built a simple event handler (shown above) 


## Conclusion
Developing in CPP is somewhat unfamiliar as I have not used it before, but with more time & practice it will come naturally. For the most part my knowledge of other languages such as JAVA & C# can be applied to learning how CPP works with slight adjustments here and there. UE Documentation proving to be handy for learning good coding standards in CPP. Unreal Engine 4 seems to be a great development tool so far and I look forward to continuing the project and testing functionality of the engine.

Daniel.





