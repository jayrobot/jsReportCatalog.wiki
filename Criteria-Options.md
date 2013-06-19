Criteria Options
================
<table>
	<colgroup>
		<col width="604" style="width: 453pt;" />
		<col width="108" style="width: 81pt;" />
		<col width="564" style="width: 423pt;" />
	</colgroup>
	<tbody>
		<tr>
			<th>Dates (old 1st digit)</th>
			<th>New criteria code</th>
			<th>Notes / implementation</th>
		</tr>
		<tr>
			<td>0=no dates</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1=Start and End dates</td>
			<td>SED</td>
			<td></td>
		</tr>
		<tr>
			<td>2=only Start Date</td>
			<td>SDO</td>
			<td></td>
		</tr>
		<tr>
			<td>3=this month & next month</td>
			<td>CMO</td>
			<td></td>
		</tr>
		<tr>
			<td>4=Quarters (default=most recently completed quarter)</td>
			<td>QTR</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Start and End dates for retention report - show which retention rates can be calculated</td>
			<td>SER</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Month and Year only (MM/YYYY)</td>
			<td>MYO</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Worker cutoff for credentialing reports (hired after) use Worker.HireDate</td>
			<td>WC0</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Worker cutoff for credentialing reports (started position after) use Worker<ROLE>InitialStart</td>
			<td>WC1</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Worker cutoff for credentialing reports (started work with families) use Worker.SupEvent or 1st event</td>
			<td>WC2</td>
			<td></td>
		</tr>
		<tr>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>Case Filters (old 2nd digit)</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>0=no case filters</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1=case filters (only @ single program level)</td>
			<td>CFI</td>
			<td></td>
		</tr>
		<tr>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>Sites (old 3rd digit)</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>0=no sites</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1=sites (only @ single program level)</td>
			<td>SIT</td>
			<td></td>
		</tr>
		<tr>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>By Supervisor/By Worker etc. (old 4th digit)</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>0=none</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1=All/By Supervisor/By FSW/By PC1 id</td>
			<td>WKL</td>
			<td></td>
		</tr>
		<tr>
			<td>2=All/By Supervisor/By FSW</td>
			<td>WKN</td>
			<td></td>
		</tr>
		<tr>
			<td>3=All/By FSW/ By PC1 id</td>
			<td>WKP</td>
			<td></td>
		</tr>
		<tr>
			<td>4=All/ By FSW</td>
			<td>WKF</td>
			<td></td>
		</tr>
		<tr>
			<td>5=By PC1 id</td>
			<td>PC1</td>
			<td>differs from 6,2 see FillPC1IDList_ChildEnrolled vs. FillPC1IDList</td>
		</tr>
		<tr>
			<td>6=All/By Supervisor</td>
			<td>SUP</td>
			<td></td>
		</tr>
		<tr>
			<td>7=All/ By FAW</td>
			<td>FAW</td>
			<td></td>
		</tr>
		<tr>
			<td>*=All/By Supervisor/By Fadv</td>
			<td>FAD</td>
			<td></td>
		</tr>
		<tr>
			<td>*=All/By Fadv/BY PC1ID</td>
			<td>FAP</td>
			<td></td>
		</tr>
		<tr>
			<td>*=All/By Worker (All types)</td>
			<td>WKA</td>
			<td></td>
		</tr>
		<tr>
			<td>PC1 demographic criteria (only for reports where ALL participants are enrolled!) (old 5th digit)</td>
			<td>NOT USED YET</td>
			<td></td>
		</tr>
		<tr>
			<td>0=none</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1= with pre/postnatal enrollment (2); race (7); ever on GA/TANF (2); Age range (2)</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>Miscellaneous (old 6th digit)</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>0=none</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1=By Status: all, enrolled, preintake, preassessment</td>
			<td>STA</td>
			<td></td>
		</tr>
		<tr>
			<td>2=PC1id Only</td>
			<td>PCO</td>
			<td>differs from 4,5 see FillPC1IDList vs. FillPC1IDList_ChildEnrolled</td>
		</tr>
		<tr>
			<td>3=Tickler Summaries: All/Supervisor/Worker & ASQ;ASQ-SE;HOME;HOMEEC; FUP; Combined</td>
			<td>TIC</td>
			<td></td>
		</tr>
		<tr>
			<td>4=HVRecord: Totals Summary; Details by Worker All/Worker</td>
			<td>HVR</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Include only under cutoff scores for ASQ History (Y/N)</td>
			<td>AUC</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Include only under cutoff scores (less than or eual to 85th percentile) for PSI History (Y/N)</td>
			<td>PUC</td>
			<td></td>
		</tr>
		<tr>
			<td>*=Referral Source breakdown for Screen/Ref Source Demo and Outcome Analysis</td>
			<td>RSB</td>
			<td>All screens/one specific referral source</td>
		</tr>
		<tr>
			<td>*=Breakdown option for Service Referrals for Count by Code report</td>
			<td>SRB</td>
			<td>All:(Service Referrals/One Page per FSW) Worker:(All ServRefs by FSW/One Page per Case)</td>
		</tr>
		<tr>
			<td>*=Breakdown option for Summary of HV Log Activities report</td>
			<td>HVB</td>
			<td>All:(Program Visits/One Page per FSW) Worker:(All Visits by FSW/One Page per Case)</td>
		</tr>
		<tr>
			<td>*=Option to include closed cases that were active during report period</td>
			<td>ICC</td>
			<td class="xl66" style="border: 0px windowtext; background-color: transparent;"></td>
		</tr>
		<tr>
			<td>*=Sort order for FAW Tickler report</td>
			<td>FTS</td>
			<td class="xl66" style="border: 0px windowtext; background-color: transparent;"></td>
		</tr>
		<tr>
			<td>*=Quality Assurance report options</td>
			<td>QAR</td>
			<td>All/Program/Case/Form Specific report</td>
		</tr>
		<tr>
			<td>*=Include cases in Pre-Intake phase</td>
			<td>IPI</td>
			<td>Used by Excel export only now</td>
		</tr>
		<tr>
			<td>*=Summary/Detail selection</td>
			<td>SUM</td>
			<td></td>
		</tr>
		<tr>
			<td*=Include inactive items</td>
			<td>III</td>
			<td></td>
		</tr>
		<tr>
			<td>Include Program selection section (old 7th digit)</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>0=No</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1=Yes</td>
			<td>PRG</td>
			<td></td>
		</tr>
		<tr>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>Run report immediately (old 8th digit)</td>
			<td>NOT USED YET</td>
			<td></td>
		</tr>
		<tr>
			<td>0=No</td>
			<td>(blank)</td>
			<td></td>
		</tr>
		<tr>
			<td>1=Yes</td>
			<td>RUN</td>
			<td></td>
		</tr>
	</tbody>
</table>