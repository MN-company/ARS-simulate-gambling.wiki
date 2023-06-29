# Customise your Google Sheets
The whole project, both the spreadsheet and the script, is designed to be fully scalable and customisable. However, there are a few rules to follow when modifying your spreadsheet. These rules are important for the proper functioning of the sheet and the script. Even a small change will result in the loss of the reference and the inability to change values.

## Simple modification of the names of the players
![Two table](https://github.com/MN-company/ARS-simulate-gambling/assets/79520277/487d4f4f-aa7c-4b4d-818a-e6bc880d6e03)

Well, with this configuration you can change all the names inside the cells. It will have no effect.
![image](https://github.com/MN-company/ARS-simulate-gambling/assets/79520277/b27578b2-ef0a-449e-9885-c64901f786cc)

However, if you also want to change the names of the sheets (user1, user2), you must open the script and replace all the words "user1" and "user2" with the sheet name. As for the formula references, they take their own course.

## Adding players
If you want to add players, the process is a little more complex: 
1. First, duplicate an existing Player Sheet so that all the formulas are the same.

2. Customize the Dealer sheet by **repeating **the formulas of the **_"Bet"_** and **_"Return"_** cells as described above, but with a different name (user3, user4, etc.) or with a _custom name_ (in this case, follow the procedure described above). 

3. Add the default values for the other players and adapt the defaultValue function by copying the pattern that the programme uses for the other players; in some cases, such as the _"Bet"_ and _"Return"_ cells, **only the name of the sheet is changed**, while the cells remain the same.

4. Add all the strings for the new players, again **just copy and paste each part**, changing the cells, variable/function name and sheet name.

5. Copy and paste a function "_calculateBalance_userN_" and change **only the values that the function will load** _(T, R, S, Q)_.

## Increase the number of betting cells

1. Copy and paste the type of bet you want to extend so that both the formatting and the formulas inside are copied.

2. In the Dealer View sheet, add the new cells to the existing formulas.

3. In the script, add the cells to any functions that operate on them. For example, on 'defaultValue' and 'calculateAllBalance'.


