## Contents

1. [Explore solutions](https://github.com/elkebir-group/CORSID-viz/wiki/How-To-Use#explore-solutions)
2. [Compare solutions](https://github.com/elkebir-group/CORSID-viz/wiki/How-To-Use#compare-solutions)
3. [Export solutions](https://github.com/elkebir-group/CORSID-viz/wiki/How-To-Use#export-solutions)

## Explore solutions

At the welcome page, the user has the option to choose the sample, genus, and subgenus. To explore the chosen sample, genus, and subgenus, the user has the option to view the CORSID viz or the CORSID-A viz. The functionality within both options is the same. 
![](https://github.com/elkebir-group/CORSID-viz/blob/120baa143612fa5c1e611f47425e21eea367b531/home_page.PNG)

Once redirected to the next page, the user has the ability to view the ID, core sequence, position, TRS-L, coverage, score, and minimum score. A maximum of 10 records can be displayed simultaneously. By toggling on the arrows or changing the page it is currently on in the bottom right corner, users can view other records. By default, the records are sorted in ascending order by ID but users can sort them by toggling on the arrows on the table header based on their needs. The user also has the ability to choose which plot they want to see in depth and furthermore compare it to another plot. Once the user clicks the `Add` button, a popup will appear on the screen and the plot that was just added will be highlighted and appear at the top of the screen directly below the index card. 

Within the added plot, the user has the ability to view the ORF, score, core start, core end, core length, ORF start, ORF end, and ORF length. At the top right corner of the plot card, the user has the ability to move the plot based on where they want to place it on the screen or delete the plot completely. 

## Compare solutions
The user can compare two plots by using the Compare feature. In order to use this feature, add a plot to the page. Now click on the `Compare` button in order to see a new card appear at the top of the screen. This highlighted card is the Comparison card.
![](https://github.com/elkebir-group/CORSID-viz/blob/a72cc59ffd3b088eeb56a4b8f8b6eec5e7f0d2f1/index_card.PNG)

## Export solutions
When users have found the desired solutions for a specific sample, they can click the corresponding `Add` button in the Plot column in the summary table. Then a solution card will pop up right below the comparison card. On the solution card's table, each row corresponds to an ORF. The first column is a column of checkboxes. By clicking the checkboxes, users can select the desired ORFs. Also, by clicking the check box at the head of this column after `All`, users can select all the ORFs. After deciding which ORFs to download, users can click on the `Download FASTA` button on the left. A FASTA file named by the sample containing the sequences of the selected ORFs will be downloaded automatically. Users can use these sequences to do BLAST or other later use. 
![](https://github.com/elkebir-group/CORSID-viz/blob/a72cc59ffd3b088eeb56a4b8f8b6eec5e7f0d2f1/plot_image.PNG)