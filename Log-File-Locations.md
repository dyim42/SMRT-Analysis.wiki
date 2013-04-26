<table>
  <tr>
	<td>Log</td>
	<td>Location</td>
	<td>Path</td>
	<td>Purpose</td>
  </tr>
  <tr>
	<td>Homer</td>
	<td>instrument:pap01</td>
	<td>/pacbio/log/homer/InstrumentControl.log.</td>
	<td>Records instrument control and workflow events and issues.</td>
  </tr>
  <tr>
	<td>Homer-mono</td>
	<td>instrument: pap01</td>
	<td>/pacbio/log/homer/homer-mono.</td>
	<td>Records mono output. Mono allows .NET code to run on linux.</td>
  </tr>
  <tr>
	<td>Otto</td>
	<td>instrument: NRT</td>
	<td>/pacbio/log/otto/ottolog-</td>
	<td>Records file server and movie acquisition events and issues.</td>
  </tr>
  <tr>
	<td>Bart</td>
	<td>instrument: pap01</td>
	<td>/pacbio/log/bart/Log_</td>
	<td>Records any network connection events to the instrument such as calculator, secondary analysis pings, and instrument
	control web services requests.</td>
  </tr>
  <tr>
	<td>Pipeline</td>
	<td>instrument: pap01</td>
	<td>/data/imports/pap0*/spool/Analysis_Results/.log</td>
	<td>Records primary analysis trc, pls, and bas file creation events and issues.</td>
  </tr>
  <tr>
	<td>Transfer</td>
	<td>instrument: pap02-04</td>
	<td>/pacbio/log/oixfer/oixfer-.log</td>
	<td>Records any data transfer attempts and the result of that attempt.</td>
  </tr>
  <tr>
	<td>RS Touch</td>
	<td>instrument: pap01</td>
	<td>/data/logxfer/guipc/Users/pbi/AppData/Roaming/Pacific Biosciences/RS Touch</td>
	<td>Records any events and issues relating to RS Touch.</td>
  </tr>
  <tr>
	<td>RS Remote</td>
	<td>Windows 7 Machine</td>
	<td>C:UsersAppDataRoamingPacific BiosciencesRS Remote</td>
	<td>Records any events and issues relating to RS Remote.</td>
  </tr>
  <tr>
	<td>RS Remote</td>
	<td>Windows XP Machine</td>
	<td>C:Documents and SettingsApplication DataPacificBiosciencesRS Remote</td>
	<td>Records any events and issues relating to RS Remote.</td>
  </tr>
  <tr>
	<td>SMRT Portal</td>
	<td>SMRT Analysis Linux Server</td>
	<td>$SEYMOUR_HOME/common/log/smrtportal/</td>
	<td>Records any SMRT Portal web GUI events and issues.</td>
  </tr>
  <tr>
	<td>kodos</td>
	<td>SMRT Analysis Linux Server</td>
	<td>$SEYMOUR_HOME/common/log/autoDaemon/</td>
	<td>Records any automatic secondary analysis events and issues.</td>
  </tr>
  <tr>
	<td>tomcat</td>
	<td>SMRT Analysis Web Server</td>
	<td>$SEYMOUR_HOME/redist/tomcat/logs/</td>
	<td>Records web server events and issues.</td>
  </tr>
  <tr>
	<td>reference uploader</td>
	<td>SMRT Analysis Linux Server</td>
	<td>$SEYMOUR_HOME/common/log/referenceUploader/</td>
	<td>Records any events and issues when a reference is imported to SMRT Portal.</td>
  </tr>
  <tr>
	<td>smrtview</td>
	<td>SMRT Analysis Linux Server</td>
	<td>$SEYMOUR_HOME/common/log/smrtview/</td>
	<td>Records any SMRT View Java events and issues.</td>
  </tr>
  <tr>
	<td>SMRT pipe job</td>
	<td>SMRT Analysis Linux Server</td>
	<td>$SEYMOUR_HOME/common/jobs///log/smrtpipe.log</td>
	<td>Records all analysis events and issues when running a SMRT Pipe job.</td>
  </tr>
  <tr>
	<td>distributed SMRTpipe job</td>
	<td>SMRT Analysis Linux child node</td>
	<td>*Look for tmp directory in smrtpipe.log. It should look something like /tmp/tmp6w8WPk/tmpdvRNDh/_err</td>
	<td>Records all analysis events and issues that happen when the job is spawned off to a child node.</td>
  </tr>
</table>