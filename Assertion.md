<h1>Element</h1>

<h3>verify_element_text_eql_exMsg
<table>
<tr>
<td>CheckCancelStatus</td>
<td>id=elementId</td>
<td>verify_element_text_eql_exMsg</td>
<td>Cancelled</td>
</tr>
</table>
</h3> <br>

Compares the element text with expected message, If it's not equal, testcase would fail with the message of actual against expected.

<h3>verify_element_text_inc_exMsg
<table>
<tr>
<td>CheckCancelStatus</td>
<td>id=elementId</td>
<td>verify_element_text_inc_exMsg</td>
<td>Cancelled</td>
</tr>
</table>
</h3> <br>

Verify whether the element text includes expected message, If it's not, testcase would fail with the message of actual against expected.


<h3>verify_exMsg_inc_element_text
<table>
<tr>
<td>CheckCancelStatus</td>
<td>id=elementId</td>
<td>verify_exMsg_inc_element_text</td>
<td>Cancelled</td>
</tr>
</table>
</h3> <br>

Verify whether expected message includes element text, If it's not, testcase would fail with the message of actual against expected.

<h3>verify_element_exists?
<table>
<tr>
<td>Policy Label</td>
<td>id=elementId</td>
<td>verify_element_exists?</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Checks whether element exists or not, if it doesn't exist, then test case would fail with message of element not found 

<h3>verify_element_not_exists?
<table>
<tr>
<td>Policy Label</td>
<td>id=elementId</td>
<td>verify_element_not_exists?</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Checks whether element doesn't exist, if it exist, then test case would fail with message of element DOES exist but expected to be not existed

<h3>verify_element_visible?
<table>
<tr>
<td>Policy Label</td>
<td>id=elementId</td>
<td>verify_element_visible?</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Verifies whether element is visible, if element is not visible, then test case would fail with message "element is not visible but expected to be visible"

<h3>verify_element_not_visible?
<table>
<tr>
<td>Policy Label</td>
<td>id=elementId</td>
<td>verify_element_not_visible?</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Verifies whether element is not visible, if element is visible, then test case would fail with message "element is visible but expected to be not visible"

<h3>verify_element_empty?
<table>
<tr>
<td>FieldName</td>
<td>id=elementId</td>
<td>verify_element_empty?</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Verifies whether the element has any content, If it has any content it throws the error

<h3>verify_element_not_empty?
<table>
<tr>
<td>FieldName</td>
<td>id=elementId</td>
<td>verify_element_not_empty?</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Verifies whether the element has any content, If it has not has any content it throws the error

<h1>Text Field</h1>

<h3>verify_TF_text_eql_exMsg
<table>
<tr>
<td>Verify Policy Stats</td>
<td>id=elementId</td>
<td>verify_TF_text_eql_exMsg</td>
<td>Cancelled</td>
</tr>
</table>
</h3> <br>

Verifies the text field text with expected message, if it's not equal, test case would fail with the message "Expected message doesn't match with Actual message"

<h3>verify_TF_text_inc_exMsg
<table>
<tr>
<td>Verify Policy Stats</td>
<td>id=elementId</td>
<td>verify_TF_text_inc_exMsg</td>
<td>Audit in Progress</td>
</tr>
</table>
</h3> <br>

Verifies the text field text includes expected message, if it's not equal, test case would fail with the message "Expected message doesn't match with Actual message"

<h3>verify_TF_value_eql_exMsg
<table>
<tr>
<td>Verify Policy Issue Date</td>
<td>id=elementId</td>
<td>verify_TF_value_eql_exMsg</td>
<td>01/01/2019</td>
</tr>
</table>
</h3> <br>

Verifies the text field value with expected message, if it's not equal, test case would fail with the message "Expected message doesn't match with Actual message"

<h3>verify_TF_value_inc_exMsg
<table>
<tr>
<td>Verify Full Name</td>
<td>id=elementId</td>
<td>verify_TF_value_inc_exMsg</td>
<td>Dravid</td>
</tr>
</table>
</h3> <br>

Verifies the text field value with expected message, if it's not equal, test case would fail with the message "Expected message doesn't match with Actual message"

<h3>verify_TF_exists?
<table>
<tr>
<td>Verify first name</td>
<td>id=elementId</td>
<td>verify_TF_exists?</td>
<td>exist</td>
</tr>
<tr>
<td>Verify first name</td>
<td>id=elementId</td>
<td>verify_TF_exists?</td>
<td>not-exist</td>
</tr>
</table>
</h3> <br>

Verifies the text field exist or not, if test case fail for 'exist' it will display message "field doesn't exist but expected to be existed" and for 'not-exist' it will display message "field DOES exist but expected to be not existed"

<h3>verify_TF_empty?
<table>
<tr>
<td>Verify expiration date</td>
<td>id=elementId</td>
<td>verify_TF_empty?</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Verifies the text field is blank or empty, if not blank, test case would fail and display message "This Text Field is not empty but it is expected to be empty"

<h1>Select List</h1>

<h3>verifySelectedOption
<table>
<tr>
<td>Verify State</td>
<td>id=elementId</td>
<td>verifySelectedOption</td>
<td>Texas</td>
</tr>
</table>
</h3> <br>

Verifies the selected option from select list, if the selected option is different, test case will fail with message "Given option is not the default one now, The default option currently now is =actual option="

<h3>verifyOptions
<table>
<tr>
<td>Verify State</td>
<td>id=elementId</td>
<td>verifyOptions</td>
<td>Texas</td>
</tr>
</table>
</h3> <br>

Verifies the list of options available in the select list, if any option is not there, test case will fail with message "he given below options are not found in the corresponding select list =List of options= Not Found"

<h3>verifyOptionsExcFirstOption
<table>
<tr>
<td>Verify State</td>
<td>id=elementId</td>
<td>verifyOptionsExcFirstOption</td>
<td>Texas</td>
</tr>
</table>
</h3> <br>

Verifies the list of options excluding first option available in the select list, if any option is not there, test case will fail with message "he given below options are not found in the corresponding select list =List of options= Not Found"

<h1>Button and Other</h1>

<h3>verifyLink
<table>
<tr>
<td>Verify Create Full Quote Link</td>
<td>text=Full Quote</td>
<td>verifyLink</td>
<td>exist</td>
</tr>
<tr>
<td>Verify Create Full Quote Link</td>
<td>text=Full Quote</td>
<td>verifyLink</td>
<td>not-exist</td>
</tr>
</table>
</h3> <br>

Verifies the link is exist or not, if test case fail for 'exist' it will display message "field doesn't exist but expected to be existed" and for 'not-exist' it will display message "field DOES exist but expected to be not existed"

<h3>verifyLabel
<table>
<tr>
<td>Verify Create Full Quote Label</td>
<td>xpath=//table//thead/label</td>
<td>verifyLabel</td>
<td>exist</td>
</tr>
<tr>
<td>Verify Create Full Quote Label</td>
<td>xpath=//table//thead/label</td>
<td>verifyLabel</td>
<td>not-exist</td>
</tr>
</table>
</h3> <br>

Verifies the label is exist or not, if test case fail for 'exist' it will display message "field doesn't exist but expected to be existed" and for 'not-exist' it will display message "field DOES exist but expected to be not existed"

<h3>verifyButton
<table>
<tr>
<td>Verify Save Details Button</td>
<td>id=Save</td>
<td>verifyButton</td>
<td>exist</td>
</tr>
<tr>
<td>Verify Save Details Button</td>
<td>id=Save</td>
<td>verifyButton</td>
<td>not-exist</td>
</tr>
</table>
</h3> <br>

Verifies the button is exist or not, if test case fail for 'exist' it will display message "field doesn't exist but expected to be existed" and for 'not-exist' it will display message "field DOES exist but expected to be not existed"

<h3>verify_button_enabled
<table>
<tr>
<td>Verify Button Enabled</td>
<td>id=Save</td>
<td>verify_button_enabled</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Verifies button enabled or not. If It is not enabled it throws the exception that button is not enabled.


<h3>verifyDivison
<table>
<tr>
<td>Verify Save Details Button</td>
<td>xpath=//div[@class='suggestion']</td>
<td>verifyDivison</td>
<td>exist</td>
</tr>
<tr>
<td>Verify Save Details Button</td>
<td>xpath=//div[@class='suggestion']</td>
<td>verifyDivison</td>
<td>not-exist</td>
</tr>
</table>
</h3> <br>

Verifies the division is exist or not, if test case fail for 'exist' it will display message "field doesn't exist but expected to be existed" and for 'not-exist' it will display message "field DOES exist but expected to be not existed"

<h3>verifyCheckBox
<table>
<tr>
<td>Verify Save Details Button</td>
<td>id=SameAsMailingAddress</td>
<td>verifyCheckBox</td>
<td>exist</td>
</tr>
<tr>
<td>Verify Save Details Button</td>
<td>id=SameAsMailingAddress</td>
<td>verifyCheckBox</td>
<td>not-exist</td>
</tr>
</table>
</h3> <br>

Verifies the division is exist or not, if test case fail for 'exist' it will display message "field doesn't exist but expected to be existed" and for 'not-exist' it will display message "field DOES exist but expected to be not existed"

<h3>verifyJSPopUp
<table>
<tr>
<td>Verify Alert Pop Up</td>
<td>locator=nil</td>
<td>verifyJSPopUp</td>
<td>y</td>
</tr>
</table>
</h3> <br>

Verifies the alert pop up is present, if not present, then test case will fail with message "Pop Up doesn't show up"

<h1>Working with Variables and preRequisite</h1>

<h3>verify_var1_eql_var2
<table>
<tr>
<td>Verify variables</td>
<td>a</td>
<td>verify_var1_eql_var2</td>
<td>b</td>
</tr>
</table>
</h3> <br>

Verifies the value stored in two variables are equal, if not equal, then test case will fail with message "Expected value doesn't match with actual value"

<h3>verify_var1_not_equal_to_var2
<table>
<tr>
<td>Verify var1<>var2</td>
<td>a</td>
<td>verify_var1_not_equal_to_var2</td>
<td>b</td>
</tr>
</table>
</h3> <br>

Verify the contents of the variables are not equal. If it is equal, then it throws the error. 

<h3>verify_var_eql_preReq
<table>
<tr>
<td>Verify policy number</td>
<td>a</td>
<td>verify_var_eql_preReq</td>
<td>PolicyId</td>
</tr>
</table>
</h3> <br>

Verifies the value stored in variables with prerequisite are equal, if not equal, then test case will fail with message "Expected value doesn't match with actual value"