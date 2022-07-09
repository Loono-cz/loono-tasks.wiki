When user clicks on this button then system opens bottom sheet with two choices. Button “vyšetřil jsem se“ is active only when the card “samovyšetření“ is in the section “vyšetři se“

![image-20220209-175250](https://user-images.githubusercontent.com/101713252/177988910-75f82193-0f94-4322-84e4-a235456211c4.png)

on the button sheet:

- when user clicks on “Je to v pořádku“ THEN system shows next screen and stores the data

   for the first self-examination: (for male is different design):

   ![image-20220209-180813](https://user-images.githubusercontent.com/101713252/177989293-7cb29a27-9574-472f-9463-5c4b3dafce3c.png)

   for further self-examination (without shield):

   ![image-20220209-181057](https://user-images.githubusercontent.com/101713252/177989717-89562286-ebda-48e4-bd97-dea09259f3fb.png)

   for further self examination (with a shield):

   ![image-20220209-181138](https://user-images.githubusercontent.com/101713252/177989381-da6977bb-441f-4cfe-baac-8e2317ac45ac.png)

   Progress bar and shield logic is described in TODO 

   When user clicks on button “pokračovat“ the system moves to the main screen (with right order of the card “samovyšetření“ and with    correctly calculated points).

- when user clicks on “Něco jsem našel / něco jsem našla“ then system opens a screen described in [LOON-498 Creating page "co dělat když" (with-findings)](https://github.com/Loono-cz/loono-tasks/wiki/LOON-498-Creating-page-%22co-dělat-když%22-(with-findings))  and stores the data.