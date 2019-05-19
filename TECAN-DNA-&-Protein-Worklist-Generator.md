<h2> Welcome to the TECAN DNA & Protein Worklist Generator wiki! <!h2>

![alt text](https://i.imgur.com/r4Y28wD.png)

The worklist generator is a desktop application that rewrites DNA concentration (A260) and/or protein concentration (A280) measured on the Unchained Labs Lunatic spectrophotometer into a file read on TECAN Freedom EVOware 2.3 software for automated sample dilution. Note: This application is written specifically for Lunatic spectrophotometer files; however, additional spectrophotometer instruments could be incorporated. 


<i> Below is an image of the Unchained Labs Lunatic instrument </i>

![alt text](https://i.imgur.com/9q0ODSG.png) 


<i> A .xlsx summary file is generated from the Lunatic software, which is piped into the worklist generator. </i>

![alt text](https://i.imgur.com/wqTkGPd.png)




The purpose of this worklist generator is to rapidly generate unanimous sample dilutions for DNA and protein samples. For example, if you seek a DNA concentration of 200 ng.uL for 96 DNA plasmid preps that range in concentration from 300 - 500 ng.uL, this application would create a TECAN-readable worklist for automated sample dilution. The same concept applies for diluting protein samples in a high-throughput fashion. 



<i>Below is an example .gwl worklist file parsed by TECAN EVOware 2.3.</i>

![alt text](https://i.imgur.com/ilfwhjb.png)




<h3> How to navigate the application: </h3>

<b>Front Page:</b> A prompt for selecting DNA dilution or protein dilution. A 'close' button is present for exiting the application. <br>

![alt text](https://i.imgur.com/r4Y28wD.png)


<b>Select DNA:</b> A prompt will ask if you would like to make an extra sample plate to outsource for Sanger sequencing. (Current option is Sequetech; GeneWiz and other sequencing companies are planned for inclusion.)

![alt text](https://i.imgur.com/vJME1Pm.png)

If selected "Yes", the application will be directed to this page [SeqYes]:<br>
If selected "No", the application will direct you to the dilution page [DNAFront]:

![alt text](https://i.imgur.com/cq4wAvB.png)



This feature will allow the user to aliquot DNA sample onto a separate 96-well plate to send for Sanger sequencing to his or her sequencing company of choice. This page will also generate a sequencing order form (.csv) that is to be attached to the sequencing order.<br>
<br>
The following categories: sequencing company (Sequetech), volume DNA sample to be aliquoted, forward primer, reverse primer, sequence plate name, and labware will be autofilled; however the user has the freedom to change this information.<br>
<br>
<b>Sequencing Company (Sequetech):</b> Desired sequencing company for DNA samples. (Currently Sequetech)<br>
<b>Volume DNA for Sequencing (uL):</b> Volume to be drawn from neat sample for sequencing.<br>
<b>Forward Primer Name:</b> Forward primer name or code to be processed by sequencing company.<br>
<b>Reverse Primer Name:</b> Reverse primer name or code to be processed by sequencing company.<br>
<b>Sequencing Plate Name:</b> Sequencing plate name as labeled on TECAN deck layout.<br>
<b>Sequencing Plate Labware:</b> Sequencing plate labware name as labeled on TECAN deck layout.<br><br>


Click "Submit" and the application will be directed to this page:<br>
<i>Note</i>: The user may navigate back to any previous page to modify input information.<br><br>
![alt text](https://i.imgur.com/c55yOMw.png)
<br>
Again, the user has freedom to change any default text, whether DNA concentration, product volume, starting well, labware name, etc. <br><br>

![alt text](https://i.imgur.com/SrtPldT.png)
<br>
Click "Submit" when all fields are filled. All information provided will be accounted for in the DNA worklist generator. <br><br>

![alt text](https://i.imgur.com/iAGV9fm.png)
<br><br>

<b>Front Page:</b> <br>

![alt text](https://i.imgur.com/r4Y28wD.png)
<br><br>
<b>Select Protein:</b> Similar to the DNA worklist generator page, the protein front page will appear. Unlike the DNA worklist front page, there are no user inputs for TECAN elution volume and diluent type. Similar to DNA front page, though text is filled by default, the user may tailor the information to his or her need. 
<br><br>
Click "Submit" when all fields are filled. All information provided will be accounted for in the protein worklist generator. <br><br>
![alt text](https://i.imgur.com/yl0I1kD.png)
<br>

![alt text](https://i.imgur.com/wkKNSmY.png)

![alt text](https://i.imgur.com/qSGJGb1.png)