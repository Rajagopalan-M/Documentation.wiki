<h1>Text Field</h1>

<h2>setText
<table>
<tr>
<td>Set element's Text to variable a</td>
<td>class=PageTitle</td>
<td>setText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text from any element(eg: span, heading) and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setTextFieldText
<table>
<tr>
<td>Set text of textfield to variable a</td>
<td>id=firstname</td>
<td>setTextFieldText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text of a textfield and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setTextFieldValue
<table>
<tr>
<td>Set value of textfield to variable a</td>
<td>id=firstname</td>
<td>setTextFieldValue</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the value of a textfield and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setLabelText
<table>
<tr>
<td>Set text of label to variable a</td>
<td>class=PageTitle</td>
<td>setLabelText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text of any label element and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setDivText
<table>
<tr>
<td>Set text of div to variable a</td>
<td>id=infoDiv</td>
<td>setDivText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text of any div element and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setLinkText
<table>
<tr>
<td>Set text of div to variable a</td>
<td>xpath=//div[@id='info']/a</td>
<td>setLinkText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text of any link element and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setSelectListText
<table>
<tr>
<td>Set text of selectlist to variable a</td>
<td>id=country</td>
<td>setSelectListText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text of any selectlist and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setSelectListText
<table>
<tr>
<td>Set text of selectlist to variable a</td>
<td>id=country</td>
<td>setSelectListText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text of any selectlist and stores it into a variable.
<br>Note : This variable can be used in the same testcase only, not in any other test case.

<h2>setResult
<table>
<tr>
<td>Set text of variable to another variable QuoteId</td>
<td>VAR_a</td>
<td>setResult</td>
<td>QuoteId</td>
</tr>
<tr>
<td>Set text of element to variable QuoteId</td>
<td>id=quoteNumber</td>
<td>setResult</td>
<td>QuoteId</td>
</tr>
</table>
</h2> <br>
Takes the text from a variable or any element and stores it into a variable, this variable can be used in further testcases.
<br>Note : This variable can be used in the same scenario only, not in any other scenario.

<h2>printText
<table>
<tr>
<td>Print variable a</td>
<td>locator=nil</td>
<td>printText</td>
<td>a</td>
</tr>
</table>
</h2> <br>
printText can be used to print the value of variable in a log file.

<h2>setPreRequisite
<table>
<tr>
<td>Set prerequisite value in variable a</td>
<td>QuoteId</td>
<td>setPreRequisite</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the value from a prerequisite and stores it into a variable.

<h2>applyRegEx
<table>
<tr>
<td>Extract value or text from variable a</td>
<td>(?<=Policy:) \w+-\w+</td>
<td>applyRegEx</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text stored in a variable and extracts the certain text or value by applying regular expression and stored it in the same variable.


<h2>applyRegEx
<table>
<tr>
<td>Extract value or text from variable a</td>
<td>(?<=Policy:) \w+-\w+</td>
<td>applyRegEx</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Takes the text stored in a variable and extracts the certain text or value by applying regular expression and stored it in the same variable.

<h2>setResult_into_Svar
<table>
<tr>
<td>Set variable value into scenario variable Quote</td>
<td>a</td>
<td>setResult_into_Svar</td>
<td>Quote</td>
</tr>
</table>
</h2> <br>
Take a value from variable and sets it into scenario variable, this scenario variable can be used in other scenarios as well.

<h2>setScenarioResult
<table>
<tr>
<td>Set scenario variable value into variable a</td>
<td>Quote</td>
<td>setScenarioResult</td>
<td>a</td>
</tr>
</table>
</h2> <br>
Take a value from scenario variable and sets it into a variable, this scenario variable can be from a different scenario.