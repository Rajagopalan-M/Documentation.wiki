<h1>Text Field</h1>

<h2>type
<table>
<tr>
<td>Effective date</td>
<td>id=PQ_EffectiveDate</td>
<td>type</td>
<td>11/02/2018</td>
</tr>
</table>
</h2> <br>
Types the data into the text_field and it clears the data in the text_field before it types and also press the tab button at the end.

<h2>typeAndNoTab
<table>
<tr>
<td>SIC Code</td>
<td>id=CodeTextPrim</td>
<td>typeAndNoTab</td>
<td>3519</td>
</tr>
</table>
 </h2> <br>
Types the data into the text_field and it clears the data in the text_field before it types and it doesn't press the tab button at the end.

<h2>clearAndType<table>
<tr>
<td>Experience Mode</td>
<td>id=ChooseMod</td>
<td>clearAndType</td>
<td>10</td>
</tr>
</table> </h2> <br>
Clear the text field by pressing backspace button and then type into the text field. 

<h2>clearTypeAndNoTab<table>
<tr>
<td>Experience Mode</td>
<td>id=ChooseMod</td>
<td>clearTypeAndNoTab</td>
<td>10</td>
</tr>
</table> </h2> <br>
Clear the text field by pressing backspace button and then type into the text field and at the end, it would not press the tab button.


<h2>type_var_into_TF<table>
<tr>
<td>Customer Number</td>
<td>id=10_1_7</td>
<td>type_var_into_TF</td>
<td>VariableName</td>
</tr>
</table> </h2> <br>
Type the value in the variable into the textfield.

<h2>typeAndNoWait<table>
<tr>
<td>Insured name</td>
<td>id=PQ_MemberName</td>
<td>typeAndNoWait</td>
<td>AB & A AUTO SALES</td>
</tr>
</table> </h2> <br>

Type the text into the textfield and no wait for pageload when it tabs out.

<h2>typeInTextArea
<table>
<tr>
<td>Endorsement Notes</td>
<td>id=PQ_UWNotes</td>
<td>typeInTextArea</td>
<td>test</td>
</tr>
</table> </h2> <br>
Type into the text area 

<h2>typeInTextAreaAndNoWait<table>
<tr>
<td>Endorsement Notes</td>
<td>id=PQ_UWNotes</td>
<td>typeInTextAreaAndNoWait</td>
<td>test</td>
</tr>
</table> </h2> <br>
Type into the text area and no wait for pageload when it tabs out.

<h2>clearTextField<table>
<tr>
<td>First Name</td>
<td>id=FirstName</td>
<td>clearTextField</td>
<td>y</td>
</tr>
</table> </h2> <br>
Clear the text field.

<h2>typeRandomName<table>
<tr>
<td>Applicant First Name</td>
<td>id=PQA_FirstName</td>
<td>typeRandomName</td>
<td>10</td>
</tr>
</table>  </h2> <br>
Type the random string, data column will receive the number of character that random string has to be generated.


<h2>typeRandomNumber<table>
<tr>
<td>Driver's  Licence #</td>
<td>id=PQAUD_DLNumber</td>
<td>typeRandomNumber</td>
<td>7</td>
</tr>
</table>  </h2> <br>
Type the random number into the text_field, data column will receive total digits that random number has to be generated.

<h2>typeRandomDate<table>
<tr>
<td>DOB</td>
<td>id=PQAUD_DOB</td>
<td>typeRandomDate</td>
<td>1960-2000</td>
</tr>
</table>  </h2> <br>
Type the random date into the text_field, data column will receive the range between the years within which random date has to be generated.

<h2>typeTodayDate<table>
<tr>
<td>Today's Date</td>
<td>id=todaysDate</td>
<td>typeTodayDate</td>
<td>y</td>
</tr>
</table>  </h2> <br>
Type the today's date in mm/dd/yyyy format.

<h2>type_random_email<table>
<tr>
<td>RandomEmail</td>
<td>id=PQAUD_DOB</td>
<td>type_random_email</td>
<td>5</td>
</tr>
</table>  </h2> <br>
Type Random Email id, Data column mentions the number of character. @gmail.com will automatically be appended.


<h2>type_num_seq<table>
<tr>
<td>House Number</td>
<td>id=IDITForm@primaryAddressForDisplay@OTHER@addressVO@houseNr</td>
<td>type_num_seq</td>
<td>a=550</td>
</tr>
</table>
</h2> <br>
Types number sequentially when the testcase is being iterated.

<h2>type_one_by_one<table>
<tr>
<td>Last/Company Name</td>
<td>id=LastName</td>
<td>type_one_by_one</td>
<td>b=Rajagopalan<br>
Vicky<br>
Sujin<br>
Selva<br>
Sivaram</td>
</tr>
</table>
</h2> <br>
Types the data into the textfield one after another when iterating the testcase.

<h2>copy_t1_to_t2<table>
<tr>
<td>Last/Company Name</td>
<td>id=Loc1|id=loc2</td>
<td>copy_t1_to_t2</td>
<td></td>
</tr>
</table>
</h2> <br>
Copies the data from one text field to another. Two locators are given so first locator field data will be copied to second locator field.
	
<h2>type_pre_requisite<table>
<tr>
<td>Policy/Quote Number</td>
<td>id=shWF_DataValue</td>
<td>type_pre_requisite</td>
<td>QuoteId</td>
</tr>
</table>  </h2> <br>
Type the preRequisite into the textfield, data colum would receive the variable from which value would be extracted. If you give _ before the text, the exact text would be taken for an example, if you give _233434 then 233434 would be taken. 
