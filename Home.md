Welcome to the Stacker wiki!

Stacker is a short program that I wrote to solve a problem that I encountered at work. I needed to determine the best combination of the various inverter sizes that were available from a particular inverter supplier that would add up to a given interconnection capacity limit.

I conceptualized the problem as a physical one in which I had a door frame of a given height H that I could fill by stacking boxes of given heights. Assuming that I have an unlimited supply of each box size, I wanted to know what were all of the combinations of the given box sizes that would fill up or most nearly fill up the door frame (one dimension only).

The program interates through all of the inverter sizes and generates the quantities of each size that are needed for each possible combination; the counts are written out to a CSV file for import into an Excel spreadsheet, where I will add the PV string loading for each size and then sort out the best combinations.