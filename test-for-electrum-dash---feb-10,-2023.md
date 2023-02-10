```
---------------------------------------------------------------------------------------------------------

	[x] -- testing running both mac and android releases from here:

		    -- https://github.com/Bertrand256/electrum-dash/releases/tag/4.1.6.6

	[x] -- MAC - electrum
		  -- device:
			-- mac mini M1 - 2020
			-- Ventura 13.2

		  -- this release:
			-- Dash-Electrum-4.1.6.6-macosx.dmg
			-- https://github.com/Bertrand256/electrum-dash/releases/download/4.1.6.6/Dash-Electrum-4.1.6.6-macosx.dmg

			[x] -- downloaded app on mac - feb 10, 2023 - 7:51 am 

			[x] -- ran app as testnet - feb 10, 2023 - 8:41 am 

			-- autoconnect 

			-- connect without tor

			-- next

			-- standard wallet

			-- create a new seed

			-- next

			-- put in password
				[x] -- left encrypt wallet file

			-- next 

			-- always use latest version 
				[x] -- yes

			-- ukranian salute
				[x] -- ok

			-- you are in testnet mode (worthless coins confirm) 
				[x] -- ok
			
			-- recieve
				
				[x] -- sent some dash from another wallet

				[ ] -- noticied it was not recieved

					 "Electrum network not connected"

				[ ] -- never saw money in history 





	[x] -- ANDROID - electrum wallet 
		  -- device:
		  	-- google pixel 5 
			-- android 13
		  -- this release
			-- Electrum_DASH-4.1.6.6-arm64-v8a-release-signed.apk
			-- https://github.com/Bertrand256/electrum-dash/releases/download/4.1.6.6/Electrum_DASH_Testnet-4.1.6.6-arm64-v8a-release-signed.apk

		
			
			[x] -- added a user for testing on android
		
			[x] -- downloaded apk or app 
			
				[x] -- first try (7:00 pm-ish) feb 9, 2023 
					[x] -- testnet - arm64 - v8a - release signed - arm64

					note -- doesn't recognize this app 
						warnings as i install signed of course

						-- doesn't recognize this developer

					note -- 
						
					created seed

						cream broccoli elephant swim talent effort demand fabric cinnamon crystal world park
					
					WARNING - android - feb 9, 7:07 pm
						
						"Dash Electrum Testnet keeps stopping"


					it failed to show the keyboard to confirm the password (after seed backup code)
					i plugged in a keyboard to my pixel 

					then my pixel restarted

				[x] -- second try - feb 9, 2023 - 7:10 pm 

					-- caused phone to reboot at some point

					[x] -- tried to open app after my phone started again

				[x] -- third try -- feb 9, 2023 - 7:11 pm 

					[x] -- cleared app storage

					[x] -- tried to open and it immediately closed
						feb 9, 2023 - 7:13 pm 

			

---------------------------------------------------------------------------------------------------------

	once i learned the day after what i was supposed to be testing

	-- and then at feb 10, 2023 - 11:15 am -- found out i actally tested the right things already

	this is my repo i forked from bertrand

	https://github.com/kodetronik/electrum-dash

	Feb 10, 2023

	-- testing manual build release process	

	
	[x] -- forked repo - 9:58 am - Feb 10, 2023 - forked repo

		-- DESELECTED -- master branch only

	[x] -- verified that there were 4 commits from bertrand on feb 3, 2023 in my fork 

	[x] -- clicked on actions
	
	[x] -- clicked green "i understand my workflows"

		[x] -- clicked on build release workflow (on the left) 

		[x] -- clicked run workflow dropdown (on right)

			[x] -- made sure branch master was selected 

			[x] -- tag name
				test-0.0.001
			[x] -- target OS for build 
				android  
		
		[x] -- feb 10, 2023 -- 10:06 am  - got a Resource not accessible by integration


		[x] -- in my forked repo
			
			[x] -- click settings on the right tab

			[x] -- click on actions on the left

				[x] -- general

					[ ] -- scroll down to "Workflow permissions"

					[ ] -- change to (select radio) "Read and write permissions"

				[x] -- save 

	[x] -- clicked on actions (in my repo)

		[x] -- android build (from my github)

			[x] -- clicked on build release workflow (on the left) 

			[x] -- clicked run workflow dropdown (on right)

				[x] -- made sure branch master was selected 

				[x] -- tag name
					test-0.0.002
				[x] -- target OS for build 
					android  
				[x] -- a few unimportant release errors
					
					--> set-output command will be depricated

			[x] -- testing that android build opens 

				[ dont think its a bug ] -- android tagged as "test-0.0.002"
					-- but all of the assets are missing that name: etc:
					Electrum_DASH_Testnet-4.1.6.6-arm64-v8a-release-unsigned.apk

					[ ] -- same for mac

				[x] -- i think the build version is generated comes up in the 
					code as i remember and not the workflow

				[x] -- "this app can't be installed on your device"

					-- i think i'm missing github keys to do this - feb 10, 2023 - 11:05 am
					

		[x] -- mac build (from my github)

			[ ] -- github workflow stuff 

				[x] -- made sure branch master was selected 

				[x] -- tag name
					test-0.1.003
				[x] -- target OS for build 
					osx  

				[x] -- a few unimportant release errors

					--> set-output command will be depricated

			[ ] -- testing that mac build opens

				[x] -- it opens! - feb 10, 2023 - 11:07 am 

				[x] -- electrum network not connected again
					-- feb 10, 2023 - 11:09 am 

these pictures are the errors in my forked repo from bertrand

```
![pictures of errors 1](https://i.imgur.com/J0uSyLP.png)

![pictures of errors 2](https://i.imgur.com/SjFfKEg.png)
