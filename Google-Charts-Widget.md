The Google Charts Widget uses the wrapper directive for Google Chart Tools [angular-google-charts](http://angular-google-chart.github.io/angular-google-chart/) to create several types of charts.

This widget requires a Data Source, indicating where the data will come from. The following table illustrates the configuration properties available (required properties are marked in **bold**):

Property        | JSON Key       | Default | Description
--------------- | -------------- | ------- | --------------
**Data Source** | **dataSource** |         | Name of the Data Source providing table-like data for this Widget
**Chart Type**  | **chartType**  |         | Type of the chart
Options         | options        |         | JSON object with configuration options for the chart. Refer to the [Google Charts API documentation](https://developers.google.com/chart/interactive/docs/gallery) of the selected chart type to see the list of available options.
Columns         | columns        |         | Array of columns of the table-like dataset. If not provided, the column labels will be inferred from the keys of the first dataset object. Note that this property must be used if some columns contain dates, times or datetimes or if the column role should differ from "data" (e.g. for annotations; see https://developers.google.com/chart/interactive/docs/roles).
Formatters      | formatters     |         | Optional JavaScript functions that will be applied to all the values of the specified datasource columns

