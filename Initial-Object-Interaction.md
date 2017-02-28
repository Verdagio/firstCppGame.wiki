# Development log - 28/02/2017
## Log entry 3 - Object Interaction

##Summary
Added a new CPP component which allows the player to interact with objects in the world.

## Current State
Now with a character which is able to move around the level I am now able to build object interaction.
With the initial interaction being a simple pick up and drop of objects. The task of doing this worked out to be
slightly more work than I had originally perceived, none the less it now works. Using the players current position,
& rotation I ray cast or line trace ahead of the character. When an object in the world hits the end of this line trace 
we can then interact with said object by pressing the E key or the face right gamepad button. These buttons had to be Action bound in the project settings > input > action binding section, & then coded into the Input within' the CPP component. See below:

    InputComponent = GetOwner()->FindComponentByClass<UInputComponent>();
        if (InputComponent) {
            UE_LOG(LogTemp, Warning, TEXT("Input component found"), *GetOwner()->GetName());
            ///Bind action
            InputComponent->BindAction("Grab", IE_Pressed, this, &UGrab::Grabbed);
            InputComponent->BindAction("Grab", IE_Released, this, &UGrab::Released);
        } else {
            UE_LOG(LogTemp, Error, TEXT("%s missing input component"), *GetOwner()->GetName());
        }///if else if

The _FindComponentByClass<>_ came in handy two or three times... It does exactly what it says on the tin! 

## Key Points
* Player can now be controlled using a game pad (a lot easier than the keyboard & mouse at the moment)
* Objects can now be picked up and moved around.

## Conclusion
Need coffee...

Daniel.


