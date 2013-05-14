<html>
<head>
<meta http-equiv="content-type" content="text/html;
charset=ISO-8859-1">
<title></title>
</head>
<body>
<table>
<tbody>
<tr>
<th> Log Name </th>
<th> Location </th>
<th> Path </th>
<th> Purpose </th>
</tr>
<tr>
<td><b> Homer </b></td>
<td> instrument: pap01 </td>
<td><code>
/pacbio/log/homer/InstrumentControl.log.&lt;date&gt; </code></td>
<td><i> Records instrument control and workflow events and
issues. </i></td>
</tr>
<tr>
<td><b> Homer-mono </b></td>
<td> instrument: pap01 </td>
<td><code> /pacbio/log/homer/homer-mono.&lt;date&gt; </code></td>
<td><i> Records mono output. Mono allows .NET code to run on
linux. </i></td>
</tr>
<tr>
<td><b> Otto </b></td>
<td> instrument: NRT </td>
<td><code> /pacbio/log/otto/ottolog-&lt;date&gt; </code></td>
<td><i> Records file server and movie acquisition events and
issues. </i></td>
</tr>
<tr>
<td><b> Bart </b></td>
<td> instrument: pap01 </td>
<td><code>/pacbio/log/bart/Log_&lt;date&gt;</code></td>
<td><i> Records any network connection events to the
instrument such as calculator, secondary analysis pings,
and instrument control web services requests. </i></td>
</tr>
<tr>
<td><b> Pipeline </b></td>
<td> instrument: pap01 </td>
<td><code>/data/imports/pap0*/spool/Analysis_Results/&lt;movie_context&gt;:.log</code></td>
<td><i> Records primary analysis trc, pls, and bas file
creation events and issues. </i></td>
</tr>
<tr>
<td><b> Transfer </b></td>
<td> instrument: pap02-04 </td>
<td><code>/pacbio/log/oixfer/oixfer-&lt;date&gt;.log</code></td>
<td><i> Records any data transfer attempts and the result of
that attempt. </i></td>
</tr>
<tr>
<td><b> RS Touch </b></td>
<td> instrument: pap01 </td>
<td><code> /data/logxfer/guipc/Users/pbi/AppData/<br>
Roaming/Pacific Biosciences/RS Touch </code></td>
<td><i> Records any events and issues relating to RS Touch. </i></td>
</tr>
<tr>
<td><b> RS Remote </b></td>
<td> Windows 7 Machine </td>
<td><code> C:\Users\&lt;username&gt;\AppData\Roaming\Pacific
Biosciences\RS Remote </code></td>
<td><i> Records any events and issues relating to RS Remote. </i></td>
</tr>
<tr>
<td><b> RS Remote </b></td>
<td> Windows XP Machine </td>
<td><code> C:\Documents and Settings\&lt;user name&gt;<br>
\Application Data\PacificBiosciences\RS Remote </code></td>
<td><i> Records any events and issues relating to RS Remote. </i></td>
</tr>
<tr>
<td><b> SMRT Portal </b></td>
<td> SMRT Analysis Linux Server </td>
<td><code>$SEYMOUR_HOME/common/log/smrtportal/<br>
</code> </td>
<td><i> Records any SMRT Portal web GUI events and issues. </i></td>
</tr>
<tr>
<td><b> Kodos</b><b><br>
</b> </td>
<td> SMRT Analysis Linux Server </td>
<td><code>$SEYMOUR_HOME/common/log/autoDaemon/</code></td>
<td><i> Records any automatic secondary analysis events and
issues. </i></td>
</tr>
<tr>
<td><b> Tomcat</b><b><br>
</b> </td>
<td> SMRT Analysis Web Server </td>
<td><code>$SEYMOUR_HOME/redist/tomcat/logs/</code></td>
<td><i> Records web server events and issues. </i></td>
</tr>
<tr>
<td><b> Reference Uploader </b></td>
<td> SMRT Analysis Linux Server </td>
<td><code>$SEYMOUR_HOME/common/log/referenceUploader/</code></td>
<td><i> Records any events and issues when a reference is
imported to SMRT Portal. </i></td>
</tr>
<tr>
<td><b> SMRT View</b><b><br>
</b> </td>
<td> SMRT Analysis Linux Server </td>
<td><code>$SEYMOUR_HOME/common/log/smrtview/</code></td>
<td><i> Records any SMRT View Java events and issues. </i></td>
</tr>
<tr>
<td><b> SMRT Pipe job </b></td>
<td> SMRT Analysis Linux Server </td>
<td><code>$SEYMOUR_HOME/common/jobs/&lt;jobid_prefix&gt;/&lt;jobid&gt;/log/smrtpipe.log</code></td>
<td><i> Records all analysis events and issues when running a
SMRT Pipe job. </i></td>
</tr>
<tr>
<td><b> Distributed SMRT Pipe job </b></td>
<td> SMRT Analysis Linux child node </td>
<td> *Look for tmp directory in smrtpipe.log.<br>
It should look something like<br>
<code>/tmp/tmp6w8WPk/tmpdvRNDh/&lt;job&gt;_err </code><br>
</td>
<td><i> Records all analysis events and issues that happen
when the job is spawned off to a child node.</i><i><br>
</i> </td>
</tr>
</tbody>
</table>
</body>
</html>

