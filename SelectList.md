<h2>select
<table>
<tr>
<td>Business Segment</td>
<td>id=wPQ_BusSegment</td>
<td>select</td>
<td>Package</td>
</tr>
</table>
</h2> <br>
Select the option by text since data is not preceded by text,value,label. See below to know how to specifically select using text or value or label

<h2>select
<table>
<tr>
<td>Business Segment</td>
<td>id=wPQ_BusSegment</td>
<td>select</td>
<td>text=Package</td>
</tr>
</table>
</h2> <br>

Selects the option by text

<h2>select
<table>
<tr>
<td>Business Segment</td>
<td>id=wPQ_BusSegment</td>
<td>select</td>
<td>value=Package</td>
</tr>
</table>
</h2> <br>

Selects the option by value

<h2>select
<table>
<tr>
<td>Business Segment</td>
<td>id=wPQ_BusSegment</td>
<td>select</td>
<td>label=Package</td>
</tr>
</table>
</h2> <br>

Selects the option by label

<h2>selectAndAcceptPopUp
<table>
<tr>
<td>Business Segment</td>
<td>id=wPQ_BusSegment</td>
<td>selectAndAcceptPopUp</td>
<td>Package</td>
</tr>
</table>
</h2> <br>
Select the given option in the data column in the specified select list and it accepts the pop up as a result of that selection.


<h2>multi_select
<table>
<tr>
<td>System Groups</td>
<td>id=System_Groups</td>
<td>multiSelect</td>
<td>Admin|Auto Standard UW|AUTO_PRODMGR</td>
</tr>
</table>
</h2> <br>
Select multiple options in the multiselect list. In the above example, it would select Admin,Auto Standard UW and AUTO_PRODMGR in System Groups select list. Option list has to be separated by "|".

<h2>selectJS
<table>
<tr>
<td>Business Segment</td>
<td>id=wPQ_BusSegment</td>
<td>selectJS</td>
<td>Package</td>
</tr>
</table>
</h2> <br>
Select the given option in the data column in the specified select list via Javascript and In the above example, Package option would be selected in the Business Segment selectlist. 