<html>
<head>
<meta http-equiv="content-type" content="text/html;
charset=ISO-8859-1">
<title></title>
</head>
<body>
<table width="70%">
<tbody>
<tr>
<th> Log Name </th>
<th> Location </th>
<th width="100"> Path </th>
<th> Purpose </th>
</tr>
<tr>
<td><b> Homer </b></td>
<td> instrument: pap01 </td>
<td width="100"><code>
/pacbio/log/homer/InstrumentControl.log.&lt;date&gt; </code></td>
<td> Records instrument control and workflow events and
issues. </td>
</tr>
<tr>
<td><b> Homer-mono </b></td>
<td> instrument: pap01 </td>
<td width="100"><code>
/pacbio/log/homer/homer-mono.&lt;date&gt; </code></td>
<td> Records mono output. Mono allows .NET code to run on
linux. </td>
</tr>
<tr>
<td><b> Otto </b></td>
<td> instrument: NRT </td>
<td width="100"><code> /pacbio/log/otto/ottolog-&lt;date&gt; </code></td>
<td> Records file server and movie acquisition events and
issues. </td>
</tr>
<tr>
<td><b> Bart </b></td>
<td> instrument: pap01 </td>
<td width="100"><code>/pacbio/log/bart/Log_&lt;date&gt;</code></td>
<td> Records any network connection events to the instrument
such as calculator, secondary analysis pings, and instrument
control web services requests. </td>
</tr>
<tr>
<td><b> Pipeline </b></td>
<td> instrument: pap01 </td>
<td width="100"><code>/data/imports/pap0*/spool/Analysis_Results/&lt;movie_context&gt;:.log</code></td>
<td> Records primary analysis trc, pls, and bas file creation
events and issues. </td>
</tr>
<tr>
<td><b> Transfer </b></td>
<td> instrument: pap02-04 </td>
<td width="100"><code>/pacbio/log/oixfer/oixfer-&lt;date&gt;.log</code></td>
<td> Records any data transfer attempts and the result of that
attempt. </td>
</tr>
<tr>
<td><b> RS Touch </b></td>
<td> instrument: pap01 </td>
<td width="100"><code>
/data/logxfer/guipc/Users/pbi/AppData/Roaming/Pacific
Biosciences/RS Touch </code></td>
<td> Records any events and issues relating to RS Touch. </td>
</tr>
<tr>
<td><b> RS Remote </b></td>
<td> Windows 7 Machine </td>
<td width="100"><code>
C:\Users\&lt;username&gt;\AppData\Roaming\Pacific
Biosciences\RS Remote </code></td>
<td> Records any events and issues relating to RS Remote. </td>
</tr>
<tr>
<td><b> RS Remote </b></td>
<td> Windows XP Machine </td>
<td width="100"><code> C:\Documents and Settings\&lt;user
name&gt;\Application Data\PacificBiosciences\RS Remote </code></td>
<td> Records any events and issues relating to RS Remote. </td>
</tr>
<tr>
<td><b> SMRT Portal </b></td>
<td> SMRT Analysis Linux Server </td>
<td width="100"><code>$SEYMOUR_HOME/common/log/smrtportal/<br>
</code> </td>
<td> Records any SMRT Portal web GUI events and issues. </td>
</tr>
<tr>
<td><b> Kodos</b><b><br>
</b> </td>
<td> SMRT Analysis Linux Server </td>
<td width="100"><code>$SEYMOUR_HOME/common/log/autoDaemon/</code></td>
<td> Records any automatic secondary analysis events and
issues. </td>
</tr>
<tr>
<td><b> Tomcat</b><b><br>
</b> </td>
<td> SMRT Analysis Web Server </td>
<td width="100"><code>$SEYMOUR_HOME/redist/tomcat/logs/</code></td>
<td> Records web server events and issues. </td>
</tr>
<tr>
<td><b> Reference Uploader </b></td>
<td> SMRT Analysis Linux Server </td>
<td width="100"><code>$SEYMOUR_HOME/common/log/referenceUploader/</code></td>
<td> Records any events and issues when a reference is
imported to SMRT Portal. </td>
</tr>
<tr>
<td><b> SMRT View</b><b><br>
</b> </td>
<td> SMRT Analysis Linux Server </td>
<td width="100"><code>$SEYMOUR_HOME/common/log/smrtview/</code></td>
<td> Records any SMRT View Java events and issues. </td>
</tr>
<tr>
<td><b> SMRT Pipe job </b></td>
<td> SMRT Analysis Linux Server </td>
<td width="100"><code>$SEYMOUR_HOME/common/jobs/&lt;jobid_prefix&gt;/&lt;jobid&gt;/log/smrtpipe.log</code></td>
<td> Records all analysis events and issues when running a
SMRT Pipe job. </td>
</tr>
<tr>
<td><b> Distributed SMRT Pipe job </b></td>
<td> SMRT Analysis Linux child node </td>
<td width="100"><code></code><br>
</td>
<td> Records all analysis events and issues that happen when
the job is spawned off to a child node. *Look for tmp
directory in smrtpipe.log. It should look something like
/tmp/tmp6w8WPk/tmpdvRNDh/&lt;job&gt;_err </td>
</tr>
</tbody>
</table>
</body>
</html>
