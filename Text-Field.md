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
Clears the text field and then type the data into the text_field and then press the tab button at the end.

<h2>type_with_no_clear
<table>
<tr>
<td>Effective date</td>
<td>id=PQ_EffectiveDate</td>
<td>type_with_no_clear</td>
<td>11/02/2018</td>
</tr>
</table>
</h2> <br>
Type the data into the text_field and then press the tab button at the end.



<h2>type_and_no_tab
<table>
<tr>
<td>SIC Code</td>
<td>id=CodeTextPrim</td>
<td>type_and_no_tab</td>
<td>3519</td>
</tr>
</table>
 </h2> <br>
Types the data into the text_field and it clears the data in the text_field before it types and it doesn't press the tab button at the end.

<h2>clear_and_type<table>
<tr>
<td>Experience Mode</td>
<td>id=ChooseMod</td>
<td>clear_and_type</td>
<td>10</td>
</tr>
</table> </h2> <br>
Clear the text field by pressing backspace button and then type into the text field. 

<h2>clear_type_and_no_tab<table>
<tr>
<td>Experience Mode</td>
<td>id=ChooseMod</td>
<td>clear_type_and_no_tab</td>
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

<h2>type_and_no_wait<table>
<tr>
<td>Insured name</td>
<td>id=PQ_MemberName</td>
<td>type_and_no_wait</td>
<td>AB & A AUTO SALES</td>
</tr>
</table> </h2> <br>

Type the text into the textfield and no wait for pageload when it tabs out.

<h2>type_in_textarea
<table>
<tr>
<td>Endorsement Notes</td>
<td>id=PQ_UWNotes</td>
<td>type_in_textarea</td>
<td>test</td>
</tr>
</table> </h2> <br>
Type into the text area 

<h2>type_in_textarea_and_no_wait<table>
<tr>
<td>Endorsement Notes</td>
<td>id=PQ_UWNotes</td>
<td>type_in_textarea_and_no_wait</td>
<td>test</td>
</tr>
</table> </h2> <br>
Type into the text area and no wait for pageload when it tabs out.

<h2>clear_textfield<table>
<tr>
<td>First Name</td>
<td>id=FirstName</td>
<td>clear_textfield</td>
<td>y</td>
</tr>
</table> </h2> <br>
Clear the text field.

<h2>type_random_name<table>
<tr>
<td>Driver's  Licence #</td>
<td>id=PQAUD_DLNumber</td>
<td>type_random_name</td>
<td>7</td>
</tr>
</table>  </h2> <br>
Type the random string into the text_field, random string formed using the given number of character in the data column. In the above case,it's 7.

<h2>type_random_number<table>
<tr>
<td>Driver's  Licence #</td>
<td>id=PQAUD_DLNumber</td>
<td>type_random_number</td>
<td>7</td>
</tr>
</table>  </h2> <br>
Type the random number into the text_field, data column will receive total digits that random number has to be generated.

<h2>type_random_date<table>
<tr>
<td>DOB</td>
<td>id=PQAUD_DOB</td>
<td>type_random_date</td>
<td>1960-2000</td>
</tr>
</table>  </h2> <br>
Type the random date into the text_field, data column will receive the range between the years within which random date has to be generated.

<h2>type_random_age<table>
<tr>
<td>Age</td>
<td>id=age</td>
<td>type_random_age</td>
<td>30-60</td>
</tr>
</table>  </h2> <br>
Type the random age into the text field and the data column will the range.

<h2>type_random_email<table>
<tr>
<td>Age</td>
<td>id=age</td>
<td>type_random_email</td>
<td>8</td>
</tr>
</table>  </h2> <br>
Type the random gmail id, data column will the number to generate the random string for the email.

<h2>type_today_date<table>
<tr>
<td>Today's Date</td>
<td>id=todaysDate</td>
<td>type_today_date</td>
<td>y</td>
</tr>
</table>  </h2> <br>
Type the today's date in mm/dd/yyyy format.

<h2>type_past_date<table>
<tr>
<td>Customer Since</td>
<td>id=customerSince</td>
<td>type_past_date</td>
<td>%m/%d/%Y<br>
365
</td>
</tr>
</table>  </h2> <br>
Type the past date in mm/dd/yyyy format and it will substract the number of the days which is given in the data column. In the above example, it's 365.



<h2>type_num_seq<table>
<tr>
<td>House Number</td>
<td>id=IDITForm@primaryAddressForDisplay@OTHER@addressVO@houseNr</td>
<td>type_num_seq</td>
<td>a=550</td>
</tr>
</table>
</h2> <br>
Increment the number at the end of the variable, Here it is User1, so it increments for every iteration like User1, User2, User3, User4 etc

<h2>type_seq<table>
<tr>
<td>UserName</td>
<td>id=UserName</td>
<td>type_seq</td>
<td>var=User1</td>
</tr>
</table>
</h2> <br>
Increment the number at the end of the variable, here it is User1, so it increments for every iteration like User1, User2, User3, User4 etc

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
