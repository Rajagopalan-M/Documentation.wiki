<h1>Assertion</h1>

<h2>verify_element_text_eql_exMsg
<table>
<tr>
<td>CheckCancelStatus</td>
<td>xpath=//label[normalize-space()='Policy Status:']/following-sibling::label</td>
<td>verify_element_text_eql_exMsg</td>
<td>Cancelled</td>
</tr>
</table>
</h2> <br>

Compares the element text with expected message, If it's not equal, testcase would fail with the message of actual against expected.

<h2>verify_element_text_inc_exMsg
<table>
<tr>
<td>CheckCancelStatus</td>
<td>xpath=//label[normalize-space()='Policy Status:']/following-sibling::label</td>
<td>verify_element_text_inc_exMsg</td>
<td>Cancelled</td>
</tr>
</table>
</h2> <br>

Verify whether the element text includes expected message, If it's not, testcase would fail with the message of actual against expected.


<h2>verify_exMsg_inc_element_text
<table>
<tr>
<td>CheckCancelStatus</td>
<td>xpath=//label[normalize-space()='Policy Status:']/following-sibling::label</td>
<td>verify_exMsg_inc_element_text</td>
<td>Cancelled</td>
</tr>
</table>
</h2> <br>

Verify whether expected message includes element text, If it's not, testcase would fail with the message of actual against expected.

<h2>verify_element_exists?
<table>
<tr>
<td>Policy Label</td>
<td>id=elementId</td>
<td>verify_element_exists?</td>
<td>y</td>
</tr>
</table>
</h2> <br>

Checks whether element exists or not, if it doesn't exist, then test case would fail with message of element not found 

<h2>verify_element_not_exists?
<table>
<tr>
<td>Policy Label</td>
<td>id=elementId</td>
<td>verify_element_not_exists?</td>
<td>y</td>
</tr>
</table>
</h2> <br>

Checks whether element doesn't exist, if it exist, then test case would fail with message of element DOES exist but expected to be not existed
