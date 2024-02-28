we are using the naming conventions from here, for Ks and Cypress : [W3Schools - JS naming conventions](https://www.w3schools.com/js/js_conventions.asp).

for cucumber, each, Given, Then, Feature, Scenario, should start with a Capital letter and for each sentence that describes something, it should start with a capital letter too.

example :

    Feature: The analyse button
      The webpage consits of one button, that upon clicking, will ask the backend to analyse the image and store it on a bucket

      Scenario: I press the button when it's enabled
        # when the button is enabled, it means an image as been selected
        Given The button is enabled
        When I click on the button
        Then The result text area will show informations

     Scenario: I press the button when it's disabled
       # when the button is disabled, it means an image as not been selected yet
       Given The button is disabled
       When I click on the button 
       Then Nothing happens
