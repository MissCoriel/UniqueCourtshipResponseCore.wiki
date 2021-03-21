# Explanation of Dialogue Keys

Unique Response can be divided in to three parts, **Courtship**, **Refusal**, and **Birthday**.
## Courtship Keys
These keys pertain to dating and marriage:
* **give_flowersA, give_flowersB**: This dialog is the responses for a datable NPC to accept your bouquet, where **give_flowersA** replaces **NPC.cs.3962** and **give_flowersB** replaces **NPC.cs.3963**.  It is not certain if each NPC needs both.  It **IS** recommended that you include both.
* **give_pendant**: This dialog is the response when giving an eligible NPC a Mermaid Pendant and they accept, where **give_pendant** replaces **NPC.cs.3980**.
* **stardrop_gift**: This dialog is used when you raise your spouse's heart level high enough that they give you a Stardrop, where **stardrop_gift** replace **NPC.cs.4001**.

## Birthday Keys
These keys pertain to birthday gifts.  Each NPC chooses to use either **A** or **B** but you should add both to prevent errors.  These replace **NPC.cs.4274 - NPC.cs.4281**:
* **birthdayLoveA, birthdayLoveB**: Used to express that you gave them a _loved_ gift for their birthday.
* **birthdayLikeA, birthdayLikeB**: Used to express that you gave them a _liked_ gift for their birthday.
* **birthdayDislikeA, birthdayDislikeB**: Used to express that you gave a _disliked_ or _hated_ gift for their birthday.
* **birthdayNeutralA, birthdayNeutralB**: Used to express that you gave a _neutral_ gift for their birthday.

## Refusal Keys
These keys are for NPCs to refuse your Bouquets and Mermaid Pendants in certain conditions.  They replace **NPC.cs.3956 - NPC.cs.3961** and **NPC.cs.3965 -NPC.cs.3975**: