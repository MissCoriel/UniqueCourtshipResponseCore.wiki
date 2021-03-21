# Unique Courtship Response Core Wiki

MissCoriel's Unique Courtship Response was created on 22Jan2019 as a way to increase vanilla game immersion by repurposing the generic dialog within the **StringsFromCSFiles.xnb** with questions that led to dialogue placed within each NPC's dialog files.  This was, of course, a Content Patcher mod; but the mod itself allowed users to create their own unique dialog for any NPC created by others.  This didn't always go so well and is always reported as a bug.  The problem was not easy to fix for players and either caused them to remove the NPC or UCR.  
The Response Core removes this issue by checking all NPC dialog and placing a semi-generic set to any NPC that doesn't have UCR responses.  This allows the NPC to be used while UCR is installed.  Response Core was created 15Mar2021 and as of 21Mar2021 has become the primary core to the mod.  UCR is now dependent upon it.

## Creating a Response Core Mod
Creating a Content Patcher dialog mod is all that needs to happen to make your NPC to have unique responses.  Below is an example patch for a datable NPC:
``'
		{
			"LogName": "<NPC>'s Messages",
			"Action": "EditData",
			"Target": "Characters/Dialogue/<NPC>",
			"Entries": {
				"give_flowersA": "...",
				"give_flowersB": "...",
				"give_pendant": "...",
				"stardrop_gift": "...",
				"rejectNPCA": "...",
				"rejectNPCB": "...",
				"reject_two_heartA": "...",
				"reject_two_heartB": "...",
				"reject_four_heartA": "...",
				"reject_four_heartB": "...",
				"engageA": "...",
				"engageB": "...",
				"marriedA": "...",
				"marriedB": "...",
				"refusal_knownA": "...",
				"refusal_knownB": "...",
				"refusal_botherA": "...",
				"refusal_botherB": "...",
				"refusal_no_heartsA": "...",
				"refusal_no_heartsB": "...",
				"birthdayLoveA": "...",
				"birthdayLoveB": "...",
				"birthdayLikeA": "...",
				"birthdayLikeB": "...",
				"birthdayDislikeA": "...",
				"birthdayDislikeB": "...",
				"birthdayNeutralA": "...",
				"birthdayNeutralB": "...",
			},
		},
``'