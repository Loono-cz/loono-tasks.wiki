As an analyst, i want to add a new card self-examination to the main screen so that user can simply find the card and make self-examination

## card placement

- when waiting for the first self-examination: the card "samovyšetření" is in the section "vyšetři se". This section is located first place on the main screen

- when first self-examination is completed and the use case is without findings: no findings state with waiting for the further self-examination unitl the day = next month (with the same day) minus 3 days; card "samovyšetření" is located last in the section "připomeneme ti vyšetření"; (action button "vyšetřil/a jsem" in detail of this card is disabled); date of the next self-examination = the same day as a first self-examination (but next month(s));

- when further self-examination is active: card is moved to the section “vyšetři se“ and is located on the first place on the main screen; the card is active for (+ - 3 days) - example: first self-examination = 5. 2. 2022 then next self-examination = 5. 3. 2022 and - 3 days --> 2. 3. to 8. 3)

- when further self-examination is completed (without findings) OR further self-examination is incomplete in 7 days: waiting for the further self-examination for next month (with the same day) minus 3; card "samovyšetření" is located last in the section "připomeneme ti vyšetření";

- when self-examination is with findings: card "samovyšetření" is located last in the section "připomeneme ti vyšetření"; date of the next "řekni nám výsledek" = date of the last self-examination + 56; after 56 days after waiting in state 04 is card moved to section "řekni nám výsledek" - this section is always first while contain active card "samovyšetření"; when results from doctor examination was not OK then functionality of self-examination is disabled (notifications, card "samovyšetření" etc.)

more about states and days logic in https://cesko-digital.atlassian.net/browse/LOON-502 

![image-20220209-171522](https://user-images.githubusercontent.com/101713252/177982670-26d1d1a5-9164-4f00-b402-d01e4599a1b5.png)


first self-examination:

![image-20220209-171626](https://user-images.githubusercontent.com/101713252/177982690-2d83f809-b287-4914-8ef4-8ab09979adeb.png)

