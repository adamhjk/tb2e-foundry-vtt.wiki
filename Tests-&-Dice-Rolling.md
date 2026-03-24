Tests are the heart of Torchbearer, and they are modeled in Foundry as a dice rolling dialog and post-roll interactions with the chat cards they produce. 

# Test, then Finalize

The flow is always Test to roll the dice, then Finalize in the chat card after in order to apply the effects. This lets you delete rolls you don't want, or that were done improperly, before any automation fires.

# Test Example

Here is an example of rolling an Independent Beginners Luck Carpenter test, with help from another player:

The player first clicks on the 'Carpenter' skill on their character sheet, then expands the 'Help' section and selects Karolina (because her player offered).

<img width="640" alt="image" src="https://github.com/user-attachments/assets/88af2667-3ee9-4ad8-abeb-b9e536accf27" />

Then they click roll, and the chat card shows the results:

<img width="464" alt="image" src="https://github.com/user-attachments/assets/068d9662-a9f1-4a27-9049-e5174622c6c3" />

The "Finalize" button accepts the results, and updates Ulrik's character sheet to track that he has started learning carpentry:

<img width="640" alt="image" src="https://github.com/user-attachments/assets/857a03b0-d4fd-43fc-bf18-bdf4f9b35107" />

This gives you the opportunity to re-do rolls without having to undo any side effects they may produce automatically.

# Test Dialog

<img width="640" alt="image" src="https://github.com/user-attachments/assets/07151184-28df-4bc3-92ee-7e8fd746081a" />

To make a test, click on the 'hovered' part of an Ability or Skill, or click the buttons to cast a spell or invoke a ritual. The Test Dialog window will appear.

## Independent / Versus / Disposition

<img width="640" alt="image" src="https://github.com/user-attachments/assets/f96e0723-b030-43ef-a3f1-4c8f74d35d61" />

By default, the test will be an Independent test. Click the test type button to cycle between independent, versus, or disposition.

## Log Advancement

By default, all tests whose obstacle is greater than 0 will have the 'Log Advancement' button checked. When in a conflict, this will be automatically deselected.

## Dice Pool

Lets you manually set the base dice pool. Many modifiers are added automatically, so this represents the *base* dice pool.

## Obstacle (Ob)

Sets the obstacle for an independent test. 

## Manual Modifiers

You can add manual modifiers by clicking the '+ Add Manual Modifier' button. 

<img width="640" alt="image" src="https://github.com/user-attachments/assets/3dbac26a-fea4-4329-8eb2-8be4c97034f1" />

Give your modifier a label, then select 'D', 's', or 'Ob', and the number. Press the check-mark to add the modifier. For example, if it is a smokey cavern and hard to breath, you might add 'Smokey', 'Ob', '1':

<img width="640" alt="image" src="https://github.com/user-attachments/assets/d718d6bc-05b2-4001-9316-787ac71a98c5" />

You can remove manual modifiers by hitting the 'X' next to them.

## Traits

To use traits for or against yourself, expand the Traits section.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/2eb5b979-f97f-45cb-8253-826ac1e7f411" />

You will see a list of your characters Traits, their level, and buttons to use the trait For yourself, Against yourself, or in a Versus test for your Opponent. 

## Gear & Supplies

Equipped gear & supplies that impact rolls will appear here. Expand the section, click the gear to get the listed benefit.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/c655ae33-afc8-4de4-bfe6-05f4890c8cdc" />

## Spend Persona 

We show you the calculated persona cost for this roll.

<img width="640" height="208" alt="image" src="https://github.com/user-attachments/assets/a75b067d-70a4-4c2d-9793-0a3eae2db2c9" />

### Gain Advantage 

Add advantage dice! 

### Channeling Nature 

To channel your nature, click the checkbox to add dice equal to your nature. After you roll with your nature channeled, you will be asked if it was within your Nature descriptors (which will influence the automation that fires after you finalize, depending on the results.)

<img width="473" height="752" alt="image" src="https://github.com/user-attachments/assets/0e2db8d6-e2b1-4b1d-ac8f-662049281b8a" />

If it is outside your nature, we will apply tax to your Nature.

If your nature drops to zero, we will show a chat card letting you know it has crumbled:

<img width="468" alt="image" src="https://github.com/user-attachments/assets/cffa3532-a413-47aa-94bf-da209f16e525" />

And automatically reduce your maximum nature.

## Help & Synergy

Expand the Help & Synergy section. 

<img width="640" alt="image" src="https://github.com/user-attachments/assets/a4d725b4-8fba-4148-aed4-130504deff16" />

To accept help from a party member, click their name. If they have Fate available and want to use Synergy, click the Star next to their name. They will then also log advancement when you finalize the roll. 

## Related Wise (Of Course! and Deeper Understanding)

Expand this box to select one of your wises. This will enable the post-roll use of the 'Of Course!' and 'Deeper Understanding' rules in the chat card.

<img width="460" alt="image" src="https://github.com/user-attachments/assets/c575f7b3-5805-4b4c-b4d1-1ff3de0af7dc" />

Click the buttons after to spend the Fate or Persona.

## Luck

To spend luck to explode 6's (suns), click the Luck button in the chat card.

## I am Wise (Aid)

Expand the I am Wise section to accept Aid from another players Wises.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/b420d3c4-98d0-424d-9e71-624309449d23" />

# Versus Tests

When making a Versus test, the option to set the obstacle manually disappears. Instead, there is a Challenge drop down:

<img width="640" alt="image" src="https://github.com/user-attachments/assets/2d3190e9-3896-42bc-b474-2aa145167b4c" />

One side of the test should decide to be the *initiator* (this is usually, but not always, the GM.) They use the test dialog to configure their roll, then make the roll:

<img width="465" height="545" alt="image" src="https://github.com/user-attachments/assets/fd03c841-0b38-4623-88b9-c6afcb66e150" />

Then another Player, NPC, or Monster can roll against them:

<img width="640" alt="image" src="https://github.com/user-attachments/assets/7ddb637d-7c66-45fa-a63b-9f303c96224a" />

Notice the Challenge is set to 'Ulrik - Fighter Test'. When both parties click Finalize, the test will resolve:

<img width="476" height="1235" alt="image" src="https://github.com/user-attachments/assets/cf46da7d-ffff-4ffe-96d1-d8504d579a36" />

# Disposition Tests

<img width="640" height="952" alt="image" src="https://github.com/user-attachments/assets/8a6b8a26-f2c6-44c6-a82c-f11a1ea0b565" />

These are typically rolled by the conflict captain when using the built in conflict tools, but you can roll it manually. The obstacle setting box will be replaced with a 'Base Ability' dropdown. The resulting chat card will show your disposition:

<img width="460" height="438" alt="image" src="https://github.com/user-attachments/assets/b910efa6-fd8a-424a-8b7b-e35147372e6d" />

