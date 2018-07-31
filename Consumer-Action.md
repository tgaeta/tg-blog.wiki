Welcome to the tg-blog wiki!
Consumer Action's app has been redesigned from the ground up by bringing in [Material-UI](https://material-ui.com/), [React Router](https://github.com/ReactTraining/react-router), and [Redux](https://redux.js.org/). With these changes, the CA team would like to highlight what's new and how to navigate the new UI.

1. [Styles](#styles)
2. [Navigation](#navigation)
3. [How-To](#how-to)

## Styles
### Font
  [Roboto](https://fonts.google.com/specimen/Roboto) and [Poiret One](https://fonts.google.com/specimen/Poiret+One)

### Color
![CA Color Palette](https://dzwonsemrish7.cloudfront.net/items/2s1r3M1W2V0O2O2K063h/Screen%20Shot%202018-07-25%20at%2011.38.22.png?v=0ec55180)
````scss
/* HEX */
$color1: #282C37;
$color2: #9BAEC8;
$color3: #D9E1E8;
$color4: #FAFAFA;
$color5: #2B90D9;

/* HSL */
$color1: hsla(224%, 16%, 19%, 1);
$color2: hsla(215%, 29%, 70%, 1);
$color3: hsla(208%, 25%, 88%, 1);
$color4: hsla(0%, 0%, 98%, 1);
$color5: hsla(205%, 70%, 51%, 1);

/* RGB */
$color1: rgba(40, 44, 55, 1);
$color2: rgba(155, 174, 200, 1);
$color3: rgba(217, 225, 232, 1);
$color4: rgba(250, 250, 250, 1);
$color5: rgba(43, 144, 217, 1);
````

## Navigation
 ### Dashboard
   ![Dashboard View](https://dzwonsemrish7.cloudfront.net/items/0h0L2O2y2y3l2N0P0C1R/Image%202018-07-27%20at%2010.03.54.png)

***

 ### Cases
   The cases view is a paginated list of cases. It contains a search bar to filter out a case by name, CSA, birthday, and reference number.

  ![Cases View](https://dzwonsemrish7.cloudfront.net/items/1q1R2j2V0N1U25192f0o/Screen%20Shot%202018-05-25%20at%2015.18.33.png)

***

 ### Disputes
   The disputes view is a table view of all cases with a dispute. The table is searchable by consumer, disputed on date, due on date, CSA, and the case number.

   ![Disputes View](https://dzwonsemrish7.cloudfront.net/items/0d152D0U0T0Q0n0P2g20/Screen%20Shot%202018-05-25%20at%2015.09.44.png)

***

 ### Identities
   The identities view houses individual cards that represent a Consumer. A Consumer's card is a clickable link to view their profile. Each card displays the consumer's name, case reference number, the date their identity was created, and their verification status indicated by a red or green icon.

   ![Identities View](https://dzwonsemrish7.cloudfront.net/items/0M0N3m3p1H1m442U2145/Screen%20Shot%202018-05-25%20at%2015.20.07.png)

## How-To
 ### Create an Identity
   * Click the `+` button --> Click Identity --> Input SSN and the way they contacted --> Click Submit --> Select matching Name and Birthday
   * If the consumer's details aren't available, you can manually input them by clicking `Enter details manually`
   
   ![Create Identity](https://dzwonsemrish7.cloudfront.net/items/2A3e47032T2Q2Y0z3l2X/Screen%20Recording%202018-07-27%20at%2010.06.gif)

 ### Create a Case
   * Click the ➕ button --> Click Case --> Input consumer vitals and the way they contacted --> Click Submit

   ![Create Case](https://dzwonsemrish7.cloudfront.net/items/2T2H3M0K2j2k1L1B3Y2m/Screen%20Recording%202018-07-27%20at%2010.32.gif)

 ### Search for a Case
   * Click the 🔍 button --> Input search parameters --> Click Submit

   ![Search a Case](https://dzwonsemrish7.cloudfront.net/items/0f2T3m400L19471f0T26/Screen%20Recording%202018-07-31%20at%2010.08.gif)

 ### Generate a File Disclosure and Score
   * Inside a consumer's case view, click `Generate File Disclosure` and/or `Generate Score`. The `Generate Score` button requires certain items to be verified to be visible.
   ![Generate file disclosure and score](https://dzwonsemrish7.cloudfront.net/items/3f0G3M1K1f3K2B0N2W1C/Screen%20Recording%202018-07-27%20at%2010.43.gif)

 ### Verify Consumer Info
   * Click one of the three verify buttons (email, phone, address) and input or confirm the data.

   ![Verify Consumer Info](https://dzwonsemrish7.cloudfront.net/items/0Q3O2H1n2c0C3V421b0A/Screen%20Recording%202018-07-27%20at%2010.17.gif)

 ### Actions: Block, Fraud, Impermissible, Inaccurate

1. [Styles](#styles)
2. [Navigation](#navigation)
3. [How-To](#how-to)
