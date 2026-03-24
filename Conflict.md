# Overview

<img width="640" alt="image" src="https://github.com/user-attachments/assets/71dabac4-e5a6-4276-9fd6-4090dcd656b9" />

To run a conflict, you need to:

1. Create a scene, or use one of the defaults from the Phase Scenes compendium.
1. Add the Monsters, NPCs, or Characters as Actors
1. Set their 'Team' appropriately - either Party or GM.
1. Add the tokens for everything present in the conflict to the scene
1. Initiate the conflict by clicking the Combat Encounters / Create Conflict button, or selecting all the tokens present for the conflict, right clicking one, and clicking 'Toggle Combat State'
1. Open the Conflict Playbook, set the conflict type and select captains.
1. Roll for disposition
1. Select weapons
1. Script actions
1. Resolve actions, update dispositions
1. Repeat until one sides disposition is zero
1. End the conflict.

# Create the Scene

You need a scene you can place your tokens in for combat. The built in 'Adventure Phase' scene has an overlay that makes this easy:

<img width="640" alt="image" src="https://github.com/user-attachments/assets/c2a58ac1-530c-4b3a-99ed-4e5c1cceba4c" />

# Add Actors

<img width="640" alt="image" src="https://github.com/user-attachments/assets/e781c35a-2e4c-4fd6-ac1f-a7a7c65ec9bd" />

Add actors by either creating characters or dragging Monsters or NPCs from the compendiums to the actor panel.

*You do not need to add multiple monsters to the Actors panel - one of each type will do*

## Setting their Team

Each actor has a 'Team' toggle directly underneath their portrait. 

<img width="184" height="268" alt="image" src="https://github.com/user-attachments/assets/20975ffd-c328-41db-9897-4c7399e862ef" />

This configures what 'Team' they are on for the conflict. Monsters and NPCs default to the GM team, and Character actors default to the Party.

# Drag Actors to the Canvas

Drag those present in the scene onto the canvas. Place 

*All monsters and NPCs create "unlinked actors"*. This means you can have One 'Tomb Guardian' in your actor list, and every time you drag it onto the canvas it will create a new Tomb Guardian. This makes it easy to handle conflicts with multiple monster types or NPCs.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/1e854426-ba3b-49d6-8070-6ee3075afc58" />

I place the characters in the 'Party' box, and the monsters or NPCs in the Enemy box, but it is absolutely irrelevant to the mechanics. :)

# Initiate Conflict

## The Combat Encounters Panel

You can start a conflict by going to the Combat Encounters panel and clicking 'Create Conflict'.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/52996bdc-bc81-448d-8c47-5e4e5c3aecf4" />

You can then assign the various actors to the party manually. But there is a quicker way!

## Toggle Combat State

<img width="640"  alt="image" src="https://github.com/user-attachments/assets/59630f35-2feb-465b-9df3-c1a6bd3bb952" />

Highlight all the actors on the canvas you want to include in the conflict, right click on an actor, and select "Toggle Combat State"

<img width="481" height="876" alt="image" src="https://github.com/user-attachments/assets/83ff2617-89ee-4c88-931d-ab6c8183a218" />

# Conflict Playbook

Click the 'Open Playbook' button to start the conflict. 

<img width="640" alt="image" src="https://github.com/user-attachments/assets/d4c06455-ec8b-46c6-bc23-f5adcc41ec8c" />

The conflict playbook lays out the steps for running a conflict as tabs which flow one into the next. You can always go backwards.

The Party Team and GM Team at the top will have bars reflecting the teams disposition once it is set. The middle section will change depending on what step we are on. The bottom rail shows individual actors HP, and will allow the GM and Conflict captain to change them as the conflict proceeds.

*All players should open the conflict screen*. It will auto-advance as the conflict unfolds, and they will be able to easily roll the dice when it is their characters turn.

## Setup

First, select your conflict type and give your conflict a name (this is purely for visual purposes.)

Many conflict types are pre-configured. 

Once you have assigned captains, the 'Next' button will bring everyone to the disposition screen.

### Manual Conflicts

<img width="640"  alt="image" src="https://github.com/user-attachments/assets/ac50900d-e308-4cdc-a96f-2af3ab23d17c" />

You can set the Disposition Ability & Skill, then which skills or abilities to use for Attack/Defend/Feint/Maneuver.

### Selecting Captains

<img width="1195" alt="image" src="https://github.com/user-attachments/assets/eaf29672-f60d-4388-921f-0afa29213794" />

Click the Crown icon next to a member of each Team to select the captain.

### Boss Monsters

If a monster should be a boss, select the Shield icon next to the crown to designate it as the Boss.

## Disposition

The conflict Captain (or the GM) will be able to roll the disposition for each side. It will be pre-configured with the correct actor and roll type. 

### Party Disposition

The conflict captain will see the ability to roll for party disposition:

<img width="640"  alt="image" src="https://github.com/user-attachments/assets/694e2168-0f9a-4587-ad02-9239076a48d1" />

(Other players will see 'Waiting for captain to roll...')

Clicking 'Roll' will roll the disposition. Then click 'Finalize' to accept the roll.

They will then be able to allocate the disposition amongst the party:

<img width="640"  alt="image" src="https://github.com/user-attachments/assets/e8555108-2894-43c6-9558-3e78213e1cb4" />

Set the disposition values as they want, and then click 'Distribute' to send it to the party members. Here is the view of Varg, with Ulrik as captain, having distributed disposition:

<img width="640" alt="image" src="https://github.com/user-attachments/assets/cf8998be-6f22-45a4-91d0-aa05c602e657" />

### GM Disposition

You can also set disposition from a flat value. If the monsters involved in a conflict have a flat disposition set for the conflict type, it will automatically appear here, with the appropriate modifiers for monsters of the same type.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/47fa6afc-09e2-4034-aab7-093162fe8052" />

In this conflict we have 4 Tomb Guardians, and their disposition in Kill conflicts is 4. Add 3 extra for the group, and the flat disposition is 7. 

Click the Checkmark to accept the flat disposition.

Since I allocated one as the boss, we automatically put the bulk of the HP on the boss, and very few HP to the minions:

<img width="640" alt="image" src="https://github.com/user-attachments/assets/d03830c1-b195-4085-a9ba-852934dae151" />

Hit the Distribute button to send the HP to the actors.

## Weapons

Each player should choose what weapon they are using, and the GM should decide which weapons are being used by the GM 's party.

<img width="640"  alt="image" src="https://github.com/user-attachments/assets/4d8af009-50ff-483e-92c1-14005efee807" />

Once everyone has selected a Weapon, you can move to scripting.

## Scripting

Each team then assigns who will act in each of the 3 turns, and what action they will take.

Once both sides have 'Locked In', the GM can Begin Resolution.

### Party Actions

The conflict captain discusses who will act, and what action they will take. 

<img width="640" alt="image" src="https://github.com/user-attachments/assets/b7d65094-9953-44df-9168-d333f2802e15" />

Assign who will act with the drop-down. Then click the card for the actions they want.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/5ce13b75-a2bf-4ec2-b200-b4a2e1323a17" />

When they are finished, they 'Lock In' their actions.

Players who are not the conflict captain can see the selections as they are made.

### GM Actions

The GM follows the identical pattern. The one addition is that they can 'Peek' at the actions of the Party team. This allows them to help (or take over) the assignment if the conflict captain gets in trouble.

## Resolution

<img width="640" alt="image" src="https://github.com/user-attachments/assets/f1fccaf4-bbc9-4b38-9add-3ea6a2c4ad98" />

Now the GM clicks the 'Reveal' button for each Action, showing all the players what both sides have selected.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/a4bd8cb4-4c73-46b7-ac0b-94fc2aa356ea" />

You can change the action (Independent, Versus, Nothing). If you are the player in control of a character you can click the roll button to roll the dice. The GM can roll for either. 

### Assigning HP Loss/Gain

In the above Attack/Attack scenario, the Tomb Guardians rolled 4 successes, and Ulrik rolled 1. 

The team captain can subtract 4 HP from Ulrik directly, and the GM can do the same (and can also subtract the player HP, if that is preferred.)

<img width="1478" height="644" alt="image" src="https://github.com/user-attachments/assets/22cd6a85-6a77-44c9-b200-f5eec5ea259d" />

The resulting HP loss appears on the character sheets, tokens, and in the rail.

### Reassigning Captain

If the captain is knocked out, they can use the 'Reassign Captain' drop down in the rail to pick another team member as the captain.

### Mark Resolved

When the action has been resolved, the GM clicks 'Marked Resolved', and play moves to the next action.

If the actor was KO'd, you can swap the combatant:

<img width="640" alt="image" src="https://github.com/user-attachments/assets/21027d22-28b1-46b8-9636-1c69fba11950" />

### New Round

If there is disposition remaining on both sides, and all 3 actions have been revealed, the New Round button will appear. Players will go back to selection weapons, scripting, and resolution.

### Zero Disposition

When a team reaches 0 disposition, the 'End Conflict' button will appear on the Resolve screen. 

### Conflict Ends

<img width="1206" height="1206" alt="image" src="https://github.com/user-attachments/assets/8750fc7f-ee2d-4902-a073-456f12a40f99" />

The conflict is then over, and the level of compromise is calculated. You can then click 'End Conflict' to end the conflict.