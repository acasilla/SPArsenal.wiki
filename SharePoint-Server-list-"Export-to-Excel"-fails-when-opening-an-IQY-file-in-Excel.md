# SharePoint Server list "Export to Excel" fails when opening an IQY file in Excel

## Symptom

When exporting a list from SharePoint Server ( 2016, 2019 or SPSE ) using **Export to Excel**, the downloaded `.iqy` file opens in Excel and prompts for credentials. After credentials are entered, Excel displays an error indicating that the data cannot be saved, and the list data is not imported.

In the reported scenario:

- Multiple users and sites are affected.
- The failure occurred with Microsoft 365 Apps Version 2608 and later versions tested during troubleshooting.
- The same operation succeeded when tested with Version 2607.
- Importing the list through Excel's Power Query **SharePoint List** connector succeeded.
- Adding SharePoint locations to Excel Trusted Locations did not resolve the failure.

These observations describe the reported scenario; they do not establish that every installation of those versions is affected.

## Cause

An Excel connection-handling change skipped an authentication initialization step required by the legacy IQY import workflow. Without that step, the connection could fail to authenticate when retrieving SharePoint Server list data.

As a result, entering credentials did not allow the import to complete. Browser access and Power Query import could still succeed because they followed different connection paths.

The Version 2607 comparison helped isolate the version-dependent behavior. The credential prompt alone does not indicate an incorrect password or insufficient list permissions.

## Resolution

### Workaround: Import the list using Power Query

Use the **SharePoint List** connector in Excel instead of opening the downloaded IQY file.

1. Open Excel and select **Data > Get Data**.
2. Select **From SharePoint List**. Its location within the Get Data menu can vary by Excel version.
3. Enter the URL of the SharePoint site containing the list, rather than the URL of a list view or an IQY file.
4. Select the authentication method appropriate for the site and connect using an account that can access the list.
5. In **Navigator**, select the required list.
6. Select **Transform Data** if the imported fields need adjustment. Review the required columns, filters, data types, and any structured values so the output matches the intended business view.
7. Load the results into the workbook and confirm that the expected records and values are present.

The connector workflow is documented in [Power Query SharePoint list connector](https://learn.microsoft.com/en-us/power-query/connectors/sharepoint-list).

Power Query is an alternative import method, not a repair of the IQY connection. Its output may need transformation to match the original SharePoint view.

### Permanent fix

The correction restores the authentication session handling required by legacy connections, including the IQY import workflow.

A released Excel build and update channel containing the correction should be included in the 2611 update that should be released this week ( 11-9-2026 ).

The Version 2607 test is diagnostic evidence, not a recommendation to downgrade Office.
