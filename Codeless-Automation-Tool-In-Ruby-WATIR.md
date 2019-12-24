<h2>A Minimal Introduction to the code-free automation framework</h2>

Here is an automation framework in which you don't have to code rather what's needed is Excel entry. Mere excel entry drives the browser and creates the beautiful report for you.

<h2>Introduction to WATIR</h2>

You all might have heard of Selenium but very few heard of WATIR. WATIR is purely a wrapper around Ruby selenium binding which means, when you write code in WATIR, WATIR will write code in Selenium. This framework uses WATIR to automate the testcases. 

<h2>Framework is not an exclusion of coding</h2>

As soon as I pronounce the word codeless or code-free, you might be thinking that this framework would closes the chance of coding, Definitely not! It perfectly allows you to code and allow you to invoke your self-contained module along with other modules in excel. I have detailed that later in this page how to code and invoke your code from Excel. 

<h2>Let's start now....</h2>

Here is opening sheet in Excel in which you specify the necessary details

<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>
  <script src="chrome-extension://ljdobmomdgdljniojadhoplhkpialdid/page/prompt.js"></script>
  <script src="chrome-extension://ljdobmomdgdljniojadhoplhkpialdid/page/runScript.js"></script>
  <meta http-equiv="Content-Type" content="text/html; charset=windows-1252">
  <meta name="ProgId" content="Excel.Sheet">
  <meta name="Generator" content="Microsoft Excel 15">
  <link rel="File-List" href="ExcelOutput_files/filelist.xml">
  <style id="ExcelOutput_15788_Styles">
    <!--
    table {
      mso-displayed-decimal-separator: "\.";
      mso-displayed-thousand-separator: "\,";
    }

    .xl1515788 {
      padding-top: 1px;
      padding-right: 1px;
      padding-left: 1px;
      mso-ignore: padding;
      color: windowtext;
      font-size: 10.0pt;
      font-weight: 400;
      font-style: normal;
      text-decoration: none;
      font-family: Verdana;
      mso-generic-font-family: auto;
      mso-font-charset: 0;
      mso-number-format: General;
      text-align: general;
      vertical-align: bottom;
      mso-background-source: auto;
      mso-pattern: auto;
      white-space: nowrap;
    }

    .xl6315788 {
      padding-top: 1px;
      padding-right: 1px;
      padding-left: 1px;
      mso-ignore: padding;
      color: white;
      font-size: 10.0pt;
      font-weight: 700;
      font-style: normal;
      text-decoration: none;
      font-family: Verdana;
      mso-generic-font-family: auto;
      mso-font-charset: 0;
      mso-number-format: General;
      text-align: general;
      vertical-align: bottom;
      border: .5pt solid windowtext;
      background: #2F5597;
      mso-pattern: black none;
      white-space: nowrap;
    }

    .xl6415788 {
      padding-top: 1px;
      padding-right: 1px;
      padding-left: 1px;
      mso-ignore: padding;
      color: windowtext;
      font-size: 10.0pt;
      font-weight: 400;
      font-style: normal;
      text-decoration: none;
      font-family: Verdana;
      mso-generic-font-family: auto;
      mso-font-charset: 0;
      mso-number-format: General;
      text-align: general;
      vertical-align: bottom;
      border: .5pt solid windowtext;
      mso-background-source: auto;
      mso-pattern: auto;
      white-space: nowrap;
    }

    .xl6515788 {
      padding-top: 1px;
      padding-right: 1px;
      padding-left: 1px;
      mso-ignore: padding;
      color: windowtext;
      font-size: 10.0pt;
      font-weight: 700;
      font-style: normal;
      text-decoration: none;
      font-family: Verdana;
      mso-generic-font-family: auto;
      mso-font-charset: 0;
      mso-number-format: General;
      text-align: general;
      vertical-align: bottom;
      border: .5pt solid windowtext;
      background: #DCE6F1;
      mso-pattern: black none;
      white-space: nowrap;
    }

    .xl6615788 {
      padding-top: 1px;
      padding-right: 1px;
      padding-left: 1px;
      mso-ignore: padding;
      color: windowtext;
      font-size: 10.0pt;
      font-weight: 400;
      font-style: normal;
      text-decoration: none;
      font-family: Verdana;
      mso-generic-font-family: auto;
      mso-font-charset: 0;
      mso-number-format: General;
      text-align: general;
      vertical-align: bottom;
      border: .5pt solid windowtext;
      background: red;
      mso-pattern: black none;
      white-space: nowrap;
    }

    -->
  </style>
  <script src="chrome-extension://mooikfkahbdckldjjndioackbalphokd/assets/prompt.js"></script>
</head>

<body>


<div id="ExcelOutput_15788" x:publishsource="Excel" align="left">

  <table style="border-collapse:  collapse;table-layout:fixed;width:608pt" width="808" cellspacing="0" cellpadding="0" border="0">
    
    <colgroup>
      <col style="mso-width-source:userset;mso-width-alt:13504;width:112pt" width="422">
      <col style="mso-width-source:userset;mso-width-alt:3776;width:13pt" width="118">
      <col style="mso-width-source:userset;mso-width-alt:1984;width:6pt" width="62">
      <col style="mso-width-source:userset;mso-width-alt:6592;width:24pt" width="206">
    </colgroup>
    <tbody>
    
      
      
        <tr height="17" style="height:12.75pt">
          <td height="17" class="xl6315788" width="326" style="height:12.75pt;width:245pt">NAME</td>
          <td class="xl6315788" width="118" style="border-left:none;width:89pt">TEST DURATION</td>
          <td class="xl6315788" width="62" style="border-left:none;width:47pt">STATUS</td>
          <td class="xl6315788" width="206" style="border-left:none;width:155pt">QuoteNo/PolicyNo/ClaimNo</td>
        </tr>
        
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario1-Quote2policyMulState</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">17m 49s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">QuoteToPolicy with Multiple State(Partnership)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">8m 27s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008020-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">QuoteToPolicy with Multiple State(Corporation)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">9m 21s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008023-18</td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario2-CancelPolicy</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">8m 39s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">4m 3s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013444-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 42s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008017-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Policy Cancellation(Policy side Verification -WC 2)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 53s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario3-WCPOLSReport2Policy</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">10m 28s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 51s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013447-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 8s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008015-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">WCPOLS Report For Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 27s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario4-NBForms</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">8m 23s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 56s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013445-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 59s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008019-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">NB Forms</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 26s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario5-MTCNewEndorsement</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">11m 4s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 59s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013442-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 19s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008016-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Policy To MTC New Endorsement(6)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 45s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario6-WCPOLSEndorsedPolicy</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">16m 34s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">4m 7s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013441-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">4m 40s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008021-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Policy Endorsement</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 14s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">WCPOLS_Report(7)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">4m 32s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario7-WCPOLSCancelledPolicy</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">11m 38s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">4m 1s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013446-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 28s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008018-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Policy Cancellation(8)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 47s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">WCPOLS_Report(8)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 21s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario8-AdhocActivityReport</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">0m 32s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Adhoc Report(9)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 16s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Activity Report(10)</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 15s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario9-QuoteTopolicyCAU</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">7m 22s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Quote To Policy CAU With Multiple State</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 49s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCV003865-19</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Quote To Policy CAU With One driver And One Vehicle</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 32s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCV003869-19</td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario10-Claims</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">11m 19s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 32s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013449-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">5m 5s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008022-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a New Claim</td>
            <td class="xl6415788" style="border-top:none;border-left:none">1m 29s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">AGWW00099519</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">ReserveClaimAndPayment For Medical</td>
            <td class="xl6415788" style="border-top:none;border-left:none">1m 12s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario11-PolicyEndorsementCAU</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">6m 48s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">QuoteToPolicyCAU</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 34s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCV003866-19</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">AGCSPolicyEndorsement</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 14s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario12-CancelPolicyCAU</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">4m 38s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">QuoteToPolicyCAU</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 44s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCV003867-19</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Cancel Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 53s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario13-ClaimCAU</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">9m 10s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Failed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">QuoteToPolicyCAU</td>
            <td class="xl6415788" style="border-top:none;border-left:none">3m 31s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCV003868-19</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">NewClaimCAU</td>
            <td class="xl6415788" style="border-top:none;border-left:none">5m 38s</td>
            <td class="xl6615788" style="border-top:none;border-left:none">Failed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario14-OFAC_Check</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">7m 13s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">2m 36s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013450-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">2m 10s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008024-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a New Claim</td>
            <td class="xl6415788" style="border-top:none;border-left:none">1m 22s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">AGWW00099619</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">ReserveClaimAndPayment For Medical </td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 50s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Claim Payments</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 13s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario15-CopyToSeperateQuote</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">4m 10s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Quote To Policy CAU With One driver And One Vehicle</td>
            <td class="xl6415788" style="border-top:none;border-left:none">2m 40s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCV003870-19</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Verify that system displays old policy number after copying the quote using  "Copy to separate quote" Is Equal</td>
            <td class="xl6415788" style="border-top:none;border-left:none">1m 29s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario16-CopyToSeperateQuoteP</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">4m 10s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Quote To Policy CAU With One driver And One Vehicle</td>
            <td class="xl6415788" style="border-top:none;border-left:none">2m 40s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCV003871-19</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Verify that system displays new policy number after copying the quote using  "Copy to separate quote" Is unEqual</td>
            <td class="xl6415788" style="border-top:none;border-left:none">1m 29s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario17-QuoteProposal</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">2m 9s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">QuoteProposal</td>
            <td class="xl6415788" style="border-top:none;border-left:none">2m 9s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario18-PrintWorksheetCAU</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">2m 1s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">PrintWorksheetCAU</td>
            <td class="xl6415788" style="border-top:none;border-left:none">2m 1s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario19-AuditTransaction</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">5m 18s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Create a Quote</td>
            <td class="xl6415788" style="border-top:none;border-left:none">2m 29s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">QSCW013452-1</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Convert The Quote into Policy</td>
            <td class="xl6415788" style="border-top:none;border-left:none">1m 54s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none">SCW008025-18</td>
          </tr>
        
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">AuditTransaction</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 54s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    
      
      
      
        <tr style="height:12.75pt" height="17">
          <td class="xl6515788" style="height:12.75pt;width:112pt" width="422" height="17">Scenario20-VerifyWCIRB</td>
          <td class="xl6515788" style="border-left:none;width:13pt" width="118">0m 43s</td>
          <td class="xl6515788" style="border-left:none;width:6pt" width="62">Passed</td>
          <td class="xl6515788" style="border-left:none;width:24pt" width="206"></td>
        </tr>
      

    
      
      
      
        
          <tr style="height:12.75pt" height="0">
            <td class="xl6415788" style="height:12.75pt;border-top:none" height="0">Verify Experience Mod field should be populated with the value “0.92”.</td>
            <td class="xl6415788" style="border-top:none;border-left:none">0m 43s</td>
            <td class="xl6415788" style="border-top:none;border-left:none">Passed</td>
            <td class="xl6415788" style="border-top:none;border-left:none"></td>
          </tr>
        
      

    

    <tr style="display:none" height="0">
      <td style="width:317pt" width="422"></td>
      <td style="width:89pt" width="118"></td>
      <td style="width:47pt" width="62"></td>
      <td style="width:155pt" width="206"></td>
    </tr>
    <!--[endif]-->
    </tbody>
  </table>
</div>

</body>
</html>
